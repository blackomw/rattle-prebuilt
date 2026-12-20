# Hello World with Rattle and AnTT

Build a Rattle program, then use AnTT to check two small proofs. Both examples use the compiler or standard library from the same upstream revision as the release.

## 1. Set up the kit

Use an x86-64 Linux or WSL 2 terminal on a machine with AVX2. Install Git, curl, GCC, and Bash. Start from a directory where you can create a fresh tutorial folder. The first Bazel build needs network access and can spend several minutes checking the standard library. [Upstream getting started](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/README.md#getting-started)

```bash
mkdir rattle-getting-started
cd rattle-getting-started

git clone https://github.com/blackomw/rattle-prebuilt.git
curl -fLO https://github.com/blackomw/rattle-prebuilt/releases/download/v0.1.0/rattle-kit-3237c1496-linux-amd64.tar.gz
curl -fLO https://github.com/blackomw/rattle-prebuilt/releases/download/v0.1.0/SHA256SUMS
sha256sum --ignore-missing -c SHA256SUMS
tar -xzf rattle-kit-3237c1496-linux-amd64.tar.gz

KIT="$PWD/rattle-kit-3237c1496"
EXAMPLES="$PWD/rattle-prebuilt/examples"
```

Keep this shell open so `KIT` and `EXAMPLES` are available for the remaining steps.

## 2. Run and rebuild Hello World

Run the included executable first. It prints `Hello, world!` offline.

```bash
"$KIT/bin/hello"
```

Next, copy the [Rattle example](rattle-hello/src/main.rt) into its own workspace beside the kit's source tree. The [Bazel module](rattle-hello/MODULE.bazel) points to that local Rattle toolchain, and the [build rule](rattle-hello/BUILD.bazel) adds the standard library.

```bash
cp -R "$EXAMPLES/rattle-hello" "$KIT/rattle-hello-tutorial"
(
    cd "$KIT/rattle-hello-tutorial"
    ../bin/bazel run //:hello
)
```

Bazel should report a successful build and the program should print `Hello, world!` again. In the source, `#[unconfined]` allows `main` to perform I/O, including `println!`. To try an edit, change the string in `$KIT/rattle-hello-tutorial/src/main.rt` and rerun the same Bazel command. [Rattle language guide](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/GUIDE.md)

## 3. Check your first AnTT proofs

For this part, use the standalone `antt` and `antt-core` tools. The release contains the matching AnTT source and standard library. With [rustup](https://rustup.rs/) and a C compiler installed, build the tools with Cargo. The source tree pins the Rust toolchain. If you already built these tools from the same commit, set `ANTT_TOOLS` to their directory and skip the Cargo build. [Upstream AnTT build instructions](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/antt/README.md#getting-started)

```bash
(
    cd "$KIT/rattle/antt"
    cargo build --locked --release -p antt -p antt-core
)
ANTT_TOOLS="$KIT/rattle/antt/target/release"
```

Copy the [AnTT project](antt-hello/antt-project.json) into the kit. Its `std` mount points to the included AnTT standard library. Open [`Lib.antt`](antt-hello/src/Lib.antt) to see three declarations.

- `sum` defines the expression `2 + 3`.
- `sum_is_five` opens the definition of `sum` with `unfolding sum`. The equality follows by `refl` after both sides reduce to `5`.
- `commutes` proves that addition commutes for any two natural numbers by applying the standard library's `add_comm` lemma.

```bash
cp -R "$EXAMPLES/antt-hello" "$KIT/antt-hello"
(
    cd "$KIT/antt-hello"
    "$ANTT_TOOLS/antt" check --no-cache src
    "$ANTT_TOOLS/antt" nf --no-cache src/Lib.antt sum
)
```

The check should admit three declarations with zero rejections and zero holes. The normal form is five applications of `suc` to `zero`. For a short exercise, change the `5` in the statement of `sum_is_five` to `6` and rerun the check. It should flag a `TypeMismatch`. Restore `5` before continuing.

## 4. Recheck a proof with antt-core

Generate proof artifacts in a fresh local cache, then ask the core checker to recheck the artifacts and show the checked type of `sum_is_five`.

```bash
(
    cd "$KIT/antt-hello"
    proof_cache="$(mktemp -d)"
    ANTT_CACHE_DIR="$proof_cache" "$ANTT_TOOLS/antt" check src
    "$ANTT_TOOLS/antt-core" --show hello_proofs.sum_is_five "$proof_cache"
)
```

Look for the checked item count and the type of `hello_proofs.sum_is_five`. The cache holds generated proof artifacts for this run. [AnTT primer](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/antt/docs/primer.md) · [Core checker reference](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/antt/docs/core-checker.md)
