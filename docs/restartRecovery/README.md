# Restart Recovery（停机恢复）

本目录复盘「4 validator 停机后重启无法恢复正常运行」这一故障，并**从最终修复结果反推**完整成因链。

结论先行：**两个独立缺陷叠加**——构建层的内置字节码为空（`packagesCompiled`），以及运行层的随机数/检查点间隔配置相等（`min_checkpoint_interval_ms` == `random_beacon_min_round_interval_ms`）。前者让问题长期无法被定位，后者才是「重启后无法恢复」的直接原因。

---

## 1. 现象

环境：`localMultiValidatorDeploy`，4 个验证者，宿主进程方式启动。

```bash
./rtd-mv.sh reset && ./rtd-mv.sh start
# 停掉 v2 / v3
# 再 ./rtd-mv.sh start
```

观察到的典型结果：

| 指标 | 值 |
|---|---|
| 基线（50s） | 219 219 219 220 |
| 停 2 个后 | 221（幸存者继续小幅推进） |
| 恢复后 | **221 0 0 220** ← 重启的两个节点 `last_certified_checkpoint = 0` |

日志特征：

```
consensus_core::commit_syncer: Checking to schedule fetches: synced_commit_index=0,
    highest_handled_index=0, highest_scheduled_index=0 ...
（此后不再有任何 consensus_core 输出）
```

也就是说：**重启的节点没有进入共识提交流水线**，不是"卡在同步"，而是"没有开始工作"。

---

## 2. 成因链（从最终修复反推）

### 第 1 层：内置字节码为空 —— 问题长期不可定位的根源

`crates/rtd-framework/packages_compiled/` 因 `-dirty` 版本号导致构建 panic 而一直为空（详见 `docs/packagesCompiled/`）。后果：

```
packages_compiled 空
  → BuiltInFramework 空
  → 无 147 快照时创世失败（PublishUpgradeMissingDependency / UNEXPECTED_VERIFIER_ERROR）
  → 只能手工补 147 快照，或沿用历史二进制
```

**关键副作用**：团队无法用当前源码产出一条"干净基线"，
- 有时链能起来（靠旧二进制里嵌入的旧字节码）；
- 有时起不来（靠新二进制 + 空字节码）。

于是每次实验的**代码与字节码不同源**，任何观察都不可复现——这正是停机恢复问题反复"时好时坏"的原因。

### 第 2 层：间隔配置相等 —— 直接触发死锁

`lib/cluster.sh` 会向节点注入协议覆盖：

```bash
RTD_PROTOCOL_CONFIG_OVERRIDE_min_checkpoint_interval_ms="${RTD_MV_CHECKPOINT_INTERVAL_MS:-500}"
RTD_PROTOCOL_CONFIG_OVERRIDE_random_beacon_min_round_interval_ms="${RTD_MV_RANDOM_ROUND_INTERVAL_MS:-1500}"
```

此前矩阵脚本传入的是 **200 / 200**：

```bash
RTD_MV_CHECKPOINT_INTERVAL_MS=200 RTD_MV_RANDOM_ROUND_INTERVAL_MS=200 ./rtd-mv.sh start
```

当**随机数轮次间隔 ≤ 检查点间隔**时，每个检查点都会携带一个随机数片段：

```
检查点队列持续被随机数填充
  → 队列永不排空
  → 隔离队列（quarantine）中的共识输出永不释放
  → 重启节点拿不到可执行的共识输出
  → synced_commit_index 一直是 0，cert 一直是 0
```

这是**设计层面的不变式**：随机数轮次要显著慢于检查点，否则检查点无法前进。
项目历史上的补丁 `6adba65159`（"refuse to start when rounds are at least as frequent as checkpoints"）正是针对这一点。

### 第 3 层：两者的联动

| 阶段 | 行为 | 结果 |
|---|---|---|
| A | `packages_compiled` 空 → 无法重建链 | 只能用旧二进制做实验 |
| B | 为提速把间隔调成 200/200 | 检查点队列死锁 |
| C | 重启节点 cert=0 | 被误判为"改名破坏了共识" |
| D | 反复改源码/换二进制 | 现象漂移，无法收敛 |

**只有当 A 被修复（构建出真实字节码、有了可信基线）之后，B 才能被单独隔离出来验证**：
用默认间隔（500/1500）复跑，问题立即消失。

---

## 3. 修复

| 层 | 修复 | 提交 |
|---|---|---|
| A | `-dirty` 版本号剥离，恢复 `packages_compiled` 构建 | `9089dc97` |
| A | 删除手工生成的 147 快照，回归上游「最新版本走内置」的行为 | `4cfb96b` |
| B | 启动拦截：`round_interval <= checkpoint_interval` 直接 panic，不再静默死锁 | `9089dc97` |
| B | 矩阵/编排默认值改为 500 / 1500，不再传 200/200 | `7878ea1` + 脚本默认值 |

启动拦截代码位置：`crates/rtd-core/src/consensus_handler.rs`（`ConsensusHandlerInitializer::new`）：

```rust
if cfg.random_beacon() {
    let round_interval = cfg.random_beacon_min_round_interval_ms();
    let checkpoint_interval = cfg.min_checkpoint_interval_ms();
    if round_interval <= checkpoint_interval {
        panic!("randomness round interval ({round_interval}ms) must be longer than the \
                checkpoint interval ({checkpoint_interval}ms); ...");
    }
}
```

---

## 4. 修复后的验证

同一环境、默认间隔（500/1500）：

| 轮次 | 场景 | 结果 |
|---|---|---|
| ① | 首次启动 | 87 87 87 87 |
| ② | 全部 stop → start | 170 171 171 171 |
| ③ | **kill -9 全部 → start** | 279 280 280 279 |
| ④ | **停机 30s → start** | 391 392 392 392 |
| ⑤ | 官方脚本单轮（无快照） | 90 → stop/start → 190 |

### 4.1 最终验收矩阵（stop1 / stop2 / stop3）

环境：`localMultiValidatorDeploy`，4 验证者，默认间隔 500/1500，`--` 表示该节点已停止。

| 场景 | 停掉的节点 | 基线 | 中断期间 | 恢复后 | 结论 |
|---|---|---|---|---|---|
| **stop1** | v4 | 90 91 91 91 | 166 165 163 `--` | **340 340 340 340** | 3/4 存活仍满足法定人数，出块未中断 |
| **stop2** | v3 v4 | 91 91 91 91 | 92 92 `--` `--` | **261 261 261 261** | 2/4 < 2f+1，链**预期停摆**；重启后追平 |
| **stop3** | v2 v3 v4 | 90 90 90 91 | 91 `--` `--` `--` | **260 260 260 260** | 1/4 同样停摆；重启后追平 |

判定要点：

- **停摆不是缺陷**，而是 BFT 的法定人数约束（4 节点需 ≥3 才可提交）；
- 关键指标是**恢复后四个节点的高度一致**且单调增长，没有节点停在 0 或长期掉队；
- 与修复前的对比：当时重启节点恒为 `0`，幸存者卡在固定高度不再前进。

### 4.2 病态配置的对照

间隔 200/200（随机数轮次 = 检查点间隔）时：

```
首次启动：节点在启动阶段即被拦截（基线为空）
```

即"要么明确报错，要么正常运行"，不再出现"跑起来但永远恢复不了"的中间态。

---

## 5. 快速判定（下次遇到类似现象）

| 观察 | 结论 |
|---|---|
| 重启节点 `last_certified_checkpoint` 长期为 0，幸存者停住 | 优先怀疑**间隔配置**，检查是否 `round ≤ checkpoint` |
| 日志里 `consensus_core` 仅一行 `synced_commit_index=0` 后沉默 | 同上（共识输出未被释放） |
| 创世报 `UNEXPECTED_VERIFIER_ERROR @ 0x2::accumulator_settlement` | 检查 `packages_compiled/` 是否为空（`docs/packagesCompiled/`） |
| 二进制与源码不一致 | 确认是否重新 `cargo build`，以及是否还在用 `dist/native` 的旧发布 |

排查命令：

```bash
# 1) 覆盖值是否病态
grep -n "RTD_MV_CHECKPOINT_INTERVAL_MS\|RTD_MV_RANDOM_ROUND_INTERVAL_MS" \
  link-u-smart-contract/all-in-one-deploy/localMultiValidatorDeploy/lib/cluster.sh

# 2) 字节码是否为空
ls -l rtd/crates/rtd-framework/packages_compiled/

# 3) 二进制来源
cd link-u-smart-contract/all-in-one-deploy/localMultiValidatorDeploy
bash -c 'source lib/common.sh; echo $(mv_host_bin)'
```

---

## 6. 教训

1. **构建产物为空时，任何"偶发"现象都不可信**——先固定基线，再讨论行为；
2. **配置类死锁不会报错**，只会表现为"某个节点不干活"；对这类不变式应当在启动时**主动校验**；
3. 排查顺序应是：产物是否可信 → 配置是否合法 → 代码逻辑。

---

## 7. 相关文档

| 文档 | 内容 |
|---|---|
| `docs/packagesCompiled/` | 内置字节码为空的原因与修复 |
| `docs/frameworkSnapshots/` | 快照的作用、生成方式、何时不该生成 |
