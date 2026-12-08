# Framework Snapshots（框架字节码快照）

本目录说明 `crates/rtd-framework-snapshot` 的作用、快照的生成方式，以及什么时候**不应该**生成快照。

---

## 1. 背景

创世时需要一组「系统包」（Move 字节码）：

```
0x1  move-stdlib
0x2  rtd-framework
0x3  rtd-system
0xb  bridge
0xdee9 deepbook
```

这组字节码有两个来源，由 `crates/rtd-genesis-builder/src/lib.rs` 在创世时决定：

```rust
let mut system_packages =
    rtd_framework_snapshot::load_bytecode_snapshot(parameters.protocol_version.as_u64())
        .unwrap_or_else(|_| BuiltInFramework::iter_system_packages().cloned().collect());
```

| 来源 | 实现 | 读取时机 | 何时生效 |
|---|---|---|---|
| **快照** | `crates/rtd-framework-snapshot/bytecode_snapshot/<version>/` | 运行期 `fs::read_dir` | 该版本目录存在 |
| **内置** | `BuiltInFramework`（`include_bytes!` 引用 `crates/rtd-framework/packages_compiled/*`） | 编译期嵌入 | 快照不存在 |

源码注释已经把设计意图写得很清楚：

```rust
// If we cannot find the snapshot that means that we must be at the latest version
// and we should use the latest version of the framework.
```

> 也就是说：**最新协议版本（当前 147）本来就没有快照**，它走内置路径。
> 快照只用于「已经定版、需要冻结」的旧版本。

---

## 2. 什么时候需要快照

| 场景 | 是否需要 |
|---|---|
| 当前 `MAX_PROTOCOL_VERSION`（147） | ❌ 不需要，走内置 |
| 冻结某个历史版本（例如对外发布 146） | ✅ 需要 |
| 想让某次构建的框架字节码**固定**下来，不受后续源码改动影响 | ✅ 需要 |

⚠️ 快照会**遮蔽**内置路径：一旦 `bytecode_snapshot/147` 存在，创世就再也不会使用当前源码编译出的内置字节码。
因此「为了修创世失败而手工加 147 快照」是错误的做法——应先确认内置字节码是否为空，见 `docs/packagesCompiled/`。

---

## 3. 生成方式

快照由仓库自带的二进制生成，它总是为 `ProtocolVersion::MAX` 写快照：

```bash
cd /Users/changzechuan/WenchuanProjects/RTD-Blockchain/rtd
cargo run -p rtd-framework-snapshot
```

产物：

```
crates/rtd-framework-snapshot/bytecode_snapshot/147/
├── 0x0000000000000000000000000000000000000000000000000000000000000001
├── 0x0000000000000000000000000000000000000000000000000000000000000002
├── 0x0000000000000000000000000000000000000000000000000000000000000003
├── 0x000000000000000000000000000000000000000000000000000000000000000b
└── 0x0000000000000000000000000000000000000000000000000000000000dee9
crates/rtd-framework-snapshot/manifest.json     # 版本 → git revision / 包清单
```

注意：

- 每个「文件」是一个包的全部模块（BCS 序列化），**不是 `.mv` 单模块文件**；
- 文件名即包地址，发布顺序由 `SYSTEM_PACKAGE_PUBLISH_ORDER` 固定；
- 它读的是 **`BuiltInFramework`**，所以**必须先保证 `packages_compiled` 非空**（见 `docs/packagesCompiled/`）。

---

## 4. 验证

```bash
# 1) 快照目录里应有 5 个包文件
ls crates/rtd-framework-snapshot/bytecode_snapshot/147 | wc -l    # 期望 5

# 2) 创世能跑通（临时目录，不影响现有环境）
rm -rf /tmp/gsnap && mkdir -p /tmp/gsnap
./target/debug/rtd genesis --working-dir /tmp/gsnap --committee-size 4 --force
ls /tmp/gsnap/*.yaml | wc -l                                     # 期望 7（4 验证者 + client + network + ...）
```

如果快照目录只有空目录、没有包文件，创世会报：

```
PublishUpgradeMissingDependency
  └─ VMVerificationOrDeserializationError: UNEXPECTED_VERIFIER_ERROR
       at location Module ModuleId { address: 0x2, name: "accumulator_settlement" }
```

---

## 5. 删除快照（回归上游行为）

```bash
rm -rf crates/rtd-framework-snapshot/bytecode_snapshot/147
cargo build -p rtd --bin rtd      # 内置字节码是编译期嵌入的，必须重编才生效
```

验证方式同上（创世 + 四验证者 stop/start）。本仓库已在 `4cfb96b` 删除该目录。

---

## 6. 相关文件

| 路径 | 说明 |
|---|---|
| `crates/rtd-framework-snapshot/src/lib.rs` | 快照读取、manifest 维护 |
| `crates/rtd-framework-snapshot/src/main.rs` | 快照生成器（`ProtocolVersion::MAX`） |
| `crates/rtd-genesis-builder/src/lib.rs` | 创世选择「快照 or 内置」 |
| `crates/rtd-framework/src/lib.rs` | `BuiltInFramework`（`include_bytes!`） |
