# Packages Compiled（内置框架字节码）

本目录说明 `crates/rtd-framework/packages_compiled/` 是什么、它为什么会变成空目录，以及如何修复。

---

## 1. 它是什么

`packages_compiled/` 是**编译期嵌入二进制**的框架字节码：

```
crates/rtd-framework/packages_compiled/
├── move-stdlib       ~25 KB
├── rtd-framework     ~110 KB
├── rtd-system        ~54 KB
├── deepbook          ~23 KB
└── bridge            ~21 KB
```

`crates/rtd-framework/src/lib.rs` 用 `include_bytes!` 引用它们，形成 `BuiltInFramework`：

```rust
include_bytes!(concat!(env!("CARGO_MANIFEST_DIR"), "/packages_compiled", ...))
```

创世在**找不到对应协议版本快照**时，就用这份内置字节码（见 `docs/frameworkSnapshots/`）。

> 注意：这些是**无扩展名的二进制文件**，不是目录，也不是 `.mv`。
> 用 `find ... -name '*.mv'` 判断「是否为空」会得到错误结论。

---

## 2. 生成方式（标准工作流）

```bash
cd /Users/changzechuan/WenchuanProjects/RTD-Blockchain/rtd
UPDATE=1 cargo test -p rtd-framework --test build-system-packages -- --nocapture
```

它会：

1. 把 `crates/rtd-framework/packages/**` 的 Move 源码编成模块；
2. 写出 `packages_compiled/`（5 个包文件）、`docs/`、`published_api.txt`；
3. 与已提交内容比对，有差异即提示需要提交。

**只要改动过 `packages/**` 下的 `.move` 源码或 `Move.toml`，就必须重跑这一步**，否则二进制里嵌的还是旧字节码。

---

## 3. 故障：`packages_compiled` 一直为空

### 现象

```
$ UPDATE=1 cargo test -p rtd-framework --test build-system-packages
test build_system_packages ... ok          # 显示通过
$ ls crates/rtd-framework/packages_compiled
（空）
```

创世随即失败：

```
PublishUpgradeMissingDependency
  └─ VMVerificationOrDeserializationError: UNEXPECTED_VERIFIER_ERROR
       at location Module ModuleId { address: 0x2, name: "accumulator_settlement" }
```

### 根因：`-dirty` 版本号不是 40 位 SHA

`crates/rtd-package-alt/src/rtd_flavor.rs` 在解析系统包依赖时：

```rust
rev: GitSha::try_from(sha.clone()).expect("manifest has valid sha"),
```

而 `sha` 来自 `packages.git_revision`。工作区有未提交改动时，git 描述会带上后缀：

```
b3caf9ba847819bd99b38807fa29542eb5467a9d-dirty     # 46 字符
```

`GitSha` 要求 **40 位 hex**，于是 panic：

```
panicked at crates/rtd-package-alt/src/rtd_flavor.rs:212:
manifest has valid sha: WrongLength { input: "…-dirty" }
```

测试进程 panic → 编译产物写盘步骤被跳过 → `packages_compiled/` 保持为空，而外层只看到「测试结束」，很容易误判为「构建成功」。

上游 Sui 的 CI 在**干净检出**上构建，版本号永远不含 `-dirty`，所以这个问题只在本地开发/分支改造时暴露。

### 修复

```rust
// A dirty worktree appends "-dirty" to the revision, which is not a 40-hex SHA and
// would panic the GitSha conversion below. Strip it so local builds behave like CI.
let sha = packages.git_revision.trim_end_matches("-dirty").to_string();
```

提交：`9089dc97`。

---

## 4. 修复后的验证

```bash
# 1) 产物必须是 5 个文件
ls -l crates/rtd-framework/packages_compiled/
# rtd-framework 约 110 KB；若为空或 0 字节，说明仍未构建成功

# 2) 创世不依赖快照也能过
rm -rf /tmp/gpc && mkdir -p /tmp/gpc
cargo build -p rtd --bin rtd
./target/debug/rtd genesis --working-dir /tmp/gpc --committee-size 4 --force
ls /tmp/gpc/*.yaml | wc -l          # 期望 7

# 3) 四验证者 stop / start 能恢复
cd ../../link-u-smart-contract/all-in-one-deploy/localMultiValidatorDeploy
./rtd-mv.sh reset && ./rtd-mv.sh start
```

---

## 5. 排查清单

| 检查 | 命令 | 期望 |
|---|---|---|
| 文件是否存在 | `ls -l crates/rtd-framework/packages_compiled/` | 5 个文件，非 0 字节 |
| 是否最近生成 | `ls -l --time-style=full-iso` | 时间戳晚于最近一次改动 `packages/**` |
| 构建是否真的写盘 | `UPDATE=1 cargo test … -- --nocapture` | 无 panic；随后 `ls` 有 5 个文件 |
| 二进制是否重新嵌入 | `cargo build -p rtd --bin rtd` | 改完 `packages_compiled` 必须重编 |

---

## 6. 相关文件

| 路径 | 说明 |
|---|---|
| `crates/rtd-framework/tests/build-system-packages.rs` | 生成脚本（`UPDATE=1` 才写盘） |
| `crates/rtd-framework/src/lib.rs` | `include_bytes!` 引用 `packages_compiled/` |
| `crates/rtd-package-alt/src/rtd_flavor.rs` | `-dirty` 崩溃点与修复 |
| `crates/rtd-framework/packages/**` | Move 源码（真正的编译输入） |
