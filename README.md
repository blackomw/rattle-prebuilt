# Rattle Prebuilt

An unofficial, prebuilt distribution of Anthropic's Rattle research preview for **x86-64 Linux with AVX2**, including WSL 2 on compatible hardware. It includes the Rattle compiler, matching source tree and standard library, Bazelisk, and a Hello World project. The bundled tools build Rattle programs without first bootstrapping the compiler.

## Downloads

| File | Use | Size |
| --- | --- | ---: |
| [Linux / WSL 2 kit](https://github.com/blackomw/rattle-prebuilt/releases/download/v0.1.0/rattle-kit-3237c1496-linux-amd64.tar.gz) | Extract and run on a compatible Linux system | 113 MiB |
| [Docker image archive](https://github.com/blackomw/rattle-prebuilt/releases/download/v0.1.0/rattle-kit-3237c1496-docker-linux-amd64.tar.gz) | Load the image into Docker | 234 MiB |
| [SHA256SUMS](https://github.com/blackomw/rattle-prebuilt/releases/download/v0.1.0/SHA256SUMS) | Verify either downloaded archive | |

Download the files from [Releases](https://github.com/blackomw/rattle-prebuilt/releases). Keep `SHA256SUMS` next to the downloaded archive and run `sha256sum --ignore-missing -c SHA256SUMS` in Linux or WSL.

## Run on Linux or WSL 2

```bash
tar -xzf rattle-kit-3237c1496-linux-amd64.tar.gz
cd rattle-kit-3237c1496
./bin/hello
```

The prebuilt program runs offline and prints:

```text
Hello, world!
```

### Hello World source

The kit includes this example at `rattle-hello/src/main.rt`. Follow the [Hello World tutorial](examples/README.md) for the complete [Rattle project](examples/rattle-hello/) and the [AnTT arithmetic proofs](examples/antt-hello/src/Lib.antt).

```rust
#[unconfined]
fn main() {
    println!("Hello, world!");
}
```

To rebuild and run the example, start from the extracted kit directory.

```bash
cd rattle-hello
../bin/bazel run //:hello
```

The first build needs network access to download Bazel and its dependencies. It also checks the standard library. The upstream quick start calls for GCC, 16 GiB of memory, and about 10 GB of disk space. Bazelisk uses the bundled `.bazelversion`, which pins Bazel **9.3.1**. [Upstream quick start](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/README.md#getting-started)

## Run with Docker

```bash
docker load -i rattle-kit-3237c1496-docker-linux-amd64.tar.gz
docker run --rm --network none rattle-kit:3237c1496
docker run --rm rattle-kit:3237c1496 bazel run //:hello
```

The first run command starts the prebuilt Hello World offline. The second rebuilds and runs it from source. The image includes an Ubuntu 22.04 base and the build dependencies. It runs as a non-root user and targets `linux/amd64` with AVX2.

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
