# Rattle Prebuilt

[简体中文](README.zh-CN.md)

An unofficial, prebuilt distribution of Anthropic's Rattle research preview for **x86-64 Linux with AVX2**, including WSL 2 on compatible hardware. It includes the Rattle compiler, matching source tree and standard library, Bazelisk, a runnable Hello World project, and a standalone AnTT proof walkthrough. The bundled tools build Rattle programs without first bootstrapping the compiler.

[Online Playground](https://tryrepo.dev/r/rattle/playground/) · [Downloads](#downloads) · [Run Hello World](#2-run-hello-world-with-rattle) · [Check the AnTT proofs](#3-check-your-first-antt-proofs)

## Online Playground

Want to explore before installing anything? Visit the [Rattle Playground](https://tryrepo.dev/r/rattle/playground/) for browser-based examples and an introduction to Rattle and AnTT. The downloadable toolchain and runnable examples below are available if you want to build and check the programs locally.

## Hello World examples

Run the bundled Rattle program, rebuild it from source, then check two arithmetic proofs with AnTT.

### 1. Choose an environment

#### Downloads

| File | Use | Size |
| --- | --- | ---: |
| [Linux / WSL 2 kit](https://github.com/blackomw/rattle-prebuilt/releases/download/v0.1.0/rattle-kit-3237c1496-linux-amd64.tar.gz) | Extract and run on a compatible Linux system | 113 MiB |
| [Docker image archive](https://github.com/blackomw/rattle-prebuilt/releases/download/v0.1.0/rattle-kit-3237c1496-docker-linux-amd64.tar.gz) | Load the image into Docker | 234 MiB |
| [SHA256SUMS](https://github.com/blackomw/rattle-prebuilt/releases/download/v0.1.0/SHA256SUMS) | Verify either downloaded archive | |

Both builds target x86-64 Linux with AVX2. On Linux or WSL 2, place `SHA256SUMS` next to the archive you downloaded and verify it before use.

```bash
sha256sum --ignore-missing -c SHA256SUMS
```

#### Set up on Linux or WSL 2

Extract the Linux kit in your Linux filesystem, then open the extracted directory.

```bash
tar -xzf rattle-kit-3237c1496-linux-amd64.tar.gz
cd rattle-kit-3237c1496
```

#### Load the Docker image

Load the exported image. The image includes the compiler, standard library, Bazel tools, and build dependencies, and runs as a non-root user.

```bash
docker load -i rattle-kit-3237c1496-docker-linux-amd64.tar.gz
```

### 2. Run Hello World with Rattle

```rust
#[unconfined]
fn main() {
    println!("Hello, world!");
}
```

`#[unconfined]` allows `main` to do I/O, including printing to the terminal. The source and Bazel configuration are in [`examples/rattle-hello`](examples/rattle-hello/).

#### Run on Linux or WSL 2

From the extracted kit directory, run the prebuilt program, then build and run the example from source.

```bash
./bin/hello
(cd rattle-hello && ../bin/bazel run //:hello)
```

To try a change, edit `rattle-hello/src/main.rt` in the extracted kit and rerun the Bazel command.

#### Run with Docker

The first command runs the prebuilt program with networking disabled. The second rebuilds it with Bazel and runs the new executable.

```bash
docker run --rm --network none rattle-kit:3237c1496
docker run --rm rattle-kit:3237c1496 bazel run //:hello
```

Both paths should print the same output.

```text
Hello, world!
```

The prebuilt program runs offline. The first source build needs network access to download Bazel and its dependencies, and also checks the standard library. The kit pins Bazel **9.3.1**. The upstream quick start recommends GCC, 16 GiB of memory, and about 10 GB of disk space. [Upstream quick start](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/README.md#getting-started)

### 3. Check your first AnTT proofs

The [AnTT example](examples/antt-hello/src/Lib.antt) proves `2 + 3 = 5` and shows how to use an existing theorem to prove that addition commutes.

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

`unfolding sum` lets the checker reduce `sum` to `5`, so `refl` establishes the equality. `commutes` applies the standard library's `add_comm` to any two natural numbers.

Use the extracted Linux kit for this step. If you started with Docker, switch to a Linux or WSL 2 terminal and extract the Linux kit from Step 1. Install Git, [rustup](https://rustup.rs/), and a C compiler. The kit contains the matching AnTT source, standard library, and pinned Rust toolchain configuration. [Upstream AnTT build instructions](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/antt/README.md#getting-started)

From the extracted kit directory, copy the [proof project](examples/antt-hello/) and build the standalone tools. If you already have a matching AnTT build, skip the Cargo command and set `ANTT_TOOLS` to that build's executable directory.

```bash
git clone https://github.com/blackomw/rattle-prebuilt.git
cp -R rattle-prebuilt/examples/antt-hello .
(cd rattle/antt && cargo build --locked --release -p antt -p antt-core)
ANTT_TOOLS="$PWD/rattle/antt/target/release"
```

Check the proofs and evaluate `sum`. Run these commands in the same shell.

```bash
(
    cd antt-hello
    "$ANTT_TOOLS/antt" check --no-cache src
    "$ANTT_TOOLS/antt" nf --no-cache src/Lib.antt sum
)
```

The checker should admit **3 declarations with 0 rejected and 0 holes**. The normal form is five applications of `suc` to `zero`. Try changing the `5` in `sum_is_five` to `6` and rerunning the check to see a `TypeMismatch`. Restore `5` before continuing.

### 4. Recheck a proof with antt-core

Check the example with a fresh local cache, then ask the core checker to recheck the generated artifacts and show the type of `sum_is_five`.

```bash
(
    cd antt-hello
    proof_cache="$(mktemp -d)"
    ANTT_CACHE_DIR="$proof_cache" "$ANTT_TOOLS/antt" check src
    "$ANTT_TOOLS/antt-core" --show hello_proofs.sum_is_five "$proof_cache"
)
```

Look for the checked item count and the type of `hello_proofs.sum_is_five`. [AnTT primer](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/antt/docs/primer.md) · [Core checker reference](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/antt/docs/core-checker.md)

## Build provenance

- This kit uses upstream commit [`3237c1496bb7566637d2bacf51c67d8c984d4e56`](https://github.com/anthropics/rattle/commit/3237c1496bb7566637d2bacf51c67d8c984d4e56). Both final O3 bootstrap stages matched byte for byte.
- The archives include `BUILD-INFO.txt` with the compiler and tool checksums, plus upstream and bundled-tool license notices.
- Both artifacts were tested with the prebuilt Hello World and with a fresh Bazel build from source. Bazel and AnTT caches, prechecked proof archives, and bootstrap intermediates are excluded. [Upstream cache considerations](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/README.md#security-considerations)
- The optional AnTT Mathlib benchmark corpus is available from the [upstream source tree](https://github.com/anthropics/rattle/tree/3237c1496bb7566637d2bacf51c67d8c984d4e56/antt/mathlib).

## Build process and timing

The compiler was built in Ubuntu 22.04 under WSL 2 on an Intel Core i7-11800H (8 cores, 16 threads) with about 33 GiB of memory visible to Linux. The bootstrap built AnTT for the musl target, used it to produce the initial Rattle compiler, then rebuilt the compiler through the self-hosting stages. [Upstream bootstrap instructions](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/README.md#building-from-source)

| Step | Measured elapsed time |
| --- | ---: |
| First run, including musl target setup, until WSL shut down during Stage 1 | 42 min 55 s |
| Resumed bootstrap through the final compiler, reusing local intermediates | 3 h 13 min 10 s |
| **Combined build time across both runs** | **3 h 56 min 5 s** |
| Post-build validation with the upstream `cat` example | 6 min 15 s |
| Fresh Hello World build from the extracted Linux kit | 14 min 45 s |
| Fresh Hello World build in the Docker container | 18 min 34 s |

The combined build time excludes the gap between runs and the later verification steps. The benchmarks are measurements from this machine. The packager verified the prebuilt Hello World and a clean Bazel build in both environments. The Docker image also ran the prebuilt example with networking disabled.

## Disclaimer

Rattle Prebuilt is independent community packaging of Anthropic's Rattle research preview. The upstream project describes known verification limitations and says it has not undergone a security audit. Use these builds for experiments with trusted code. The upstream project advises against production use and verification of untrusted code. [Upstream security considerations](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/README.md#security-considerations) · [Rattle threat model](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/THREAT_MODEL.md)

The release artifacts are provided as is, without warranty, subject to the terms of the licenses and notices included in the archives. Successful smoke tests cover the bundled examples in the tested environments. [Upstream license](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/LICENSE)
