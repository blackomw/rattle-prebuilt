# Rattle Prebuilt

[English](README.md) · 简体中文

这是 Anthropic Rattle 研究预览版的社区预编译发行包，适用于支持 AVX2 的 **x86-64 Linux**，也可以在符合条件的 WSL 2 环境中使用。包内有 Rattle 编译器、同版本源码和标准库、Bazelisk，以及可运行的 Hello World 项目。下面还提供了独立的 AnTT 证明教程。使用预编译工具包可以直接编译 Rattle 程序，省去编译器的自举过程。

想先在线体验？打开 [Rattle Playground](https://tryrepo.dev/r/rattle/playground/)，查看 Rattle 和 AnTT 的示例与入门演示。下面也提供了完整的本地工具包和可运行示例，方便你下载后自己编译、检查证明。

## Hello World 入门

先运行预编译的 Rattle 程序，再从源码重编。想了解 Rattle 所用的证明语言，可以接着用 AnTT 检查两个算术证明。

### 1. 选择运行环境

#### 下载

| 文件 | 用途 | 大小 |
| --- | --- | ---: |
| [Linux / WSL 2 工具包](https://github.com/blackomw/rattle-prebuilt/releases/download/v0.1.0/rattle-kit-3237c1496-linux-amd64.tar.gz) | 解压后在兼容的 Linux 环境中运行 | 113 MiB |
| [Docker 镜像导出包](https://github.com/blackomw/rattle-prebuilt/releases/download/v0.1.0/rattle-kit-3237c1496-docker-linux-amd64.tar.gz) | 导入本地 Docker | 234 MiB |
| [SHA256SUMS](https://github.com/blackomw/rattle-prebuilt/releases/download/v0.1.0/SHA256SUMS) | 校验下载的压缩包 | |

两种发行包都面向支持 AVX2 的 x86-64 Linux。在 Linux 或 WSL 2 里，把 `SHA256SUMS` 和下载的压缩包放在同一目录，再执行校验。

```bash
sha256sum --ignore-missing -c SHA256SUMS
```

#### 在 Linux 或 WSL 2 中解压

在 Linux 文件系统中解压工具包，再进入解压后的目录。

```bash
tar -xzf rattle-kit-3237c1496-linux-amd64.tar.gz
cd rattle-kit-3237c1496
```

#### 导入 Docker 镜像

镜像内有编译器、标准库、Bazel 工具和构建依赖，容器默认以非 root 用户运行。

```bash
docker load -i rattle-kit-3237c1496-docker-linux-amd64.tar.gz
```

### 2. 用 Rattle 运行 Hello World

```rust
#[unconfined]
fn main() {
    println!("Hello, world!");
}
```

`#[unconfined]` 允许 `main` 做 I/O，例如向终端打印文字。源码和 Bazel 配置都可以在仓库中查看。[Rattle Hello World 示例](examples/rattle-hello/)

#### 在 Linux 或 WSL 2 中运行

在解压目录里先运行预编译程序，再用包里的编译器从源码重编并运行。

```bash
./bin/hello
(cd rattle-hello && ../bin/bazel run //:hello)
```

你可以修改解压目录下的 `rattle-hello/src/main.rt`，再执行同一条 Bazel 命令看结果。

#### 在 Docker 中运行

第一条命令在断网的容器里运行预编译程序，第二条从源码重编并运行。

```bash
docker run --rm --network none rattle-kit:3237c1496
docker run --rm rattle-kit:3237c1496 bazel run //:hello
```

预期输出为 `Hello, world!`。预编译程序可以离线运行。第一次从源码构建需要联网下载 Bazel 和依赖，也会检查标准库。工具包固定使用 Bazel **9.3.1**。上游入门文档建议准备 GCC、16 GiB 内存和约 10 GB 磁盘空间。[上游入门说明](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/README.md#getting-started)

### 3. 用 AnTT 检查第一个证明

下面的示例证明 `2 + 3 = 5`，并调用标准库的加法交换律，证明任意两个自然数相加时可以交换顺序。[AnTT 示例源码](examples/antt-hello/src/Lib.antt)

```text
from std.Nat use ℕ, add_comm, ◌+◌
from std.Path use ◌≡◌, refl

pub sum : ℕ
sum = 2 + 3

pub sum_is_five : sum ≡ 5
unfolding sum
sum_is_five = refl

pub commutes : (n m : ℕ) → n + m ≡ m + n
commutes n m = add_comm n m
```

`unfolding sum` 让检查器展开 `sum` 的定义。两边归约为同一个数 `5` 后，`refl` 就能证明它们相等。第二个证明把标准库的 `add_comm` 应用到 `n` 和 `m` 上。

这一步使用解压后的 Linux 工具包。如果你前面用了 Docker，现在切到 Linux 或 WSL 2 终端，按第 1 步解压 Linux 包。以下步骤需要 Git、rustup 和 C 编译器。包中已有同版本的 AnTT 源码、标准库和固定的 Rust 工具链配置。[安装 rustup](https://rustup.rs/) · [上游 AnTT 构建说明](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/antt/README.md#getting-started)

在解压目录中复制证明项目并构建检查工具。如果已有同版本的 AnTT，可跳过 Cargo 构建，把 `ANTT_TOOLS` 设为现有可执行文件所在的目录。[AnTT 项目配置](examples/antt-hello/)

```bash
git clone https://github.com/blackomw/rattle-prebuilt.git
cp -R rattle-prebuilt/examples/antt-hello .
(cd rattle/antt && cargo build --locked --release -p antt -p antt-core)
ANTT_TOOLS="$PWD/rattle/antt/target/release"
```

在同一个终端里检查证明，再求 `sum` 的正规形。

```bash
(
    cd antt-hello
    "$ANTT_TOOLS/antt" check --no-cache src
    "$ANTT_TOOLS/antt" nf --no-cache src/Lib.antt sum
)
```

预期结果是 **3 个声明通过，0 个拒绝，0 个证明空洞**。正规形会显示从 `zero` 连续应用五次 `suc`，也就是自然数 `5`。可以把 `sum_is_five` 声明里的 `5` 改成 `6`，再检查一次，观察 `TypeMismatch`。继续下一步前，把它改回 `5`。

### 4. 用 antt-core 复核证明

先检查示例，把生成的证明项写入新的本地缓存，再让核心检查器复核这些证明项。

```bash
(
    cd antt-hello
    proof_cache="$(mktemp -d)"
    ANTT_CACHE_DIR="$proof_cache" "$ANTT_TOOLS/antt" check src
    "$ANTT_TOOLS/antt-core" --show hello_proofs.sum_is_five "$proof_cache"
)
```

输出中会看到复核通过的项数，以及 `hello_proofs.sum_is_five` 的类型。[AnTT 入门手册](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/antt/docs/primer.md) · [核心检查器参考](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/antt/docs/core-checker.md)

## 构建来源与验证

- 工具包基于上游提交 `3237c1496bb7566637d2bacf51c67d8c984d4e56`。自举最后两轮 O3 构建逐字节一致。[上游提交](https://github.com/anthropics/rattle/commit/3237c1496bb7566637d2bacf51c67d8c984d4e56)
- 包内的 `BUILD-INFO.txt` 记录了编译器和工具的校验值，同时附有上游及随包工具的许可证和声明。
- 两种发行包都验证了预编译 Hello World 的输出，也都用全新的 Bazel 缓存重编过示例。包内没有 Bazel 或 AnTT 缓存、预检查证明归档和自举中间产物。[上游缓存说明](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/README.md#security-considerations)
- 可选的 AnTT Mathlib 基准语料可从上游源码获取。[上游 Mathlib 目录](https://github.com/anthropics/rattle/tree/3237c1496bb7566637d2bacf51c67d8c984d4e56/antt/mathlib)

## 构建过程与耗时

实测环境是 WSL 2 中的 Ubuntu 22.04，处理器为 Intel Core i7-11800H（8 个物理核、16 个逻辑线程），Linux 可见内存约 33 GiB。自举先为 musl 目标编译 AnTT，再用 AnTT 生成初始 Rattle 编译器，最后由 Rattle 逐代重编自身。[上游自举说明](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/README.md#building-from-source)

| 步骤 | 实测耗时 |
| --- | ---: |
| 首次运行，含 musl 目标准备，WSL 在第 1 阶段关停 | 42 分 55 秒 |
| 复用本地中间产物，续跑自举直到编译器生成 | 3 小时 13 分 10 秒 |
| **两次构建合计** | **3 小时 56 分 5 秒** |
| 构建后运行上游 `cat` 示例 | 6 分 15 秒 |
| 从解压后的 Linux 工具包全新构建 Hello World | 14 分 45 秒 |
| 在 Docker 容器中全新构建 Hello World | 18 分 34 秒 |

构建总时长不含两次运行之间的间隔，也不含后续验证。以上是这台机器上的实测值。Docker 还在断网环境中验证了预编译示例。

## 免责声明

Rattle Prebuilt 是独立打包的社区发行版。上游仍处于研究预览阶段，存在已知的验证限制，且未经过安全审计。请用可信代码做实验。上游建议不要将其用于生产环境，也不要用它验证不可信代码。[上游安全说明](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/README.md#security-considerations) · [Rattle 威胁模型](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/THREAT_MODEL.md)

发布产物按随附的许可证与声明原样提供，不附带保证。这里记录的测试覆盖了所列环境和随包示例。[上游许可证](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/LICENSE)
