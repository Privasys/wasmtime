# Wasmtime SGX Fork — Rationale

This document explains every change made in the Privasys wasmtime fork to
support running wasmtime inside Intel SGX enclaves via the
[Teaclave SGX SDK](https://github.com/apache/incubator-teaclave-sgx-sdk).

The fork is maintained as a **single squashed commit rebased on top of the
upstream release tag** — never merged. The `sgx` branch is therefore always
exactly:

```
<upstream release tag>  ──►  feat(sgx): Teaclave/SGX enclave port
```

- **Upstream base:** `v51.0.1`
- **Release tag:** `privasys-v0.4.0` (consumed by `enclave-os-mini` via
  `tag = "privasys-v0.4.0"`)

All changes are gated behind `#[cfg(target_vendor = "teaclave")]` so that
non-SGX builds are completely unaffected. The port touches 13 files
(9 in `crates/wasmtime`, 2 in `crates/fiber`, plus this doc and a `README.md` note).

---

## Background

[Enclave OS (Mini)](https://github.com/Privasys/enclave-os-mini) runs
WebAssembly Components inside SGX enclaves using wasmtime's AOT
compilation pipeline. WASM apps are pre-compiled to `.cwasm` on the host,
then loaded into the enclave dynamically over the RA-TLS wire protocol.
The enclave deserializes and executes them.

SGX enclaves are a constrained environment:

- **No system calls** — `mmap`, `mprotect`, `sigaction`, `open`, etc.
  are not available.
- **No process control** — `std::process::abort()` does not exist.
- **Filtered CPUID** — the CPU feature detection instruction returns
  masked results inside SGX.
- **No filesystem** — `/tmp`, `/proc`, `/dev` do not exist.
- **Custom target triple** — the Teaclave SDK compiles to
  `x86_64-unknown-teaclave-sgx`, not `x86_64-unknown-linux-gnu`.

Wasmtime already has a `sys::custom` backend with C-ABI hooks for memory,
traps, and TLS — designed for `no_std` environments. This fork routes the
Teaclave target to that backend and fixes a handful of subsystems that
assume a full POSIX environment.

---

## Change group 1 — Route Teaclave target to `sys::custom`

### `crates/wasmtime/Cargo.toml` — New `sgx` feature + dependency gates

A new `sgx` feature is added:

```toml
sgx = ["runtime", "custom-virtual-memory", "custom-native-signals"]
```

This enables the two `custom-*` features that activate the C API backend.

Two platform-gated dependency blocks are updated to exclude Teaclave:

- **`memfd`** — Linux memory-mapped file descriptors. Excluded because SGX
  has no `/proc/self/fd` or `memfd_create`.
- **`rustix`** — Low-level POSIX bindings. Excluded because system calls
  are not available inside an enclave.

### `crates/wasmtime/build.rs` — Exclude Teaclave from `supported_os`

The build script sets `supported_os = true` for `unix + std`, which
activates the `sys::unix` module. The fix adds `&& !teaclave`:

```rust
let teaclave = cfg_is("target_vendor", "teaclave");
let supported_os = (unix || windows) && cfg!(feature = "std") && !teaclave;
```

Without this, the build would select `sys::unix` and try to compile code
that calls `mmap`, `mprotect`, `sigaction`, etc.

### `crates/wasmtime/src/runtime.rs` — Skip unix extensions

The `cfg_select!` chain that conditionally exposes `pub mod unix` (Unix-specific
extensions like `PoolingAllocationConfig::create_memfd_image`) now has a
Teaclave branch above the `unix` branch:

```rust
target_vendor = "teaclave" => {
    // SGX enclave — no unix extensions (uses sys::custom)
}
unix => {
    pub mod unix;
}
```

### `crates/wasmtime/src/runtime/vm/sys/mod.rs` — Route to `sys::custom`

The core routing change. The `cfg_select!` chain that selects the system
backend now matches Teaclave **before** `unix` (important: `cfg(unix)` is
true under Teaclave's `sgx_tstd`, so the Teaclave arm has to win first):

```rust
target_vendor = "teaclave" => {
    // SGX enclave — use the custom C API backend.
    mod custom;
    pub use custom::*;
}
windows => {
```

This is the fundamental change. The embedding crate (`enclave-os-wasm`)
provides the `extern "C"` symbols that `sys::custom::capi` declares:

| C API function | SGX implementation |
|---|---|
| `wasmtime_mmap_new` | RWX code pool (≤1 MiB) or heap alloc (>1 MiB) |
| `wasmtime_mprotect` | no-op (pool = RWX, heap = RW) |
| `wasmtime_munmap` | heap dealloc (pool pages are retained) |
| `wasmtime_mmap_remap` | zero memory |
| `wasmtime_page_size` | 4096 |
| `wasmtime_init_traps` | `sgx_register_exception_handler` (VEH) |
| `wasmtime_tls_get/set` | `AtomicPtr` (single-threaded per TCS) |
| `wasmtime_memory_image_*` | disabled (no CoW / memfd in SGX) |

---

## Change group 2 — De-activate incompatible subsystems

### 1. `crates/wasmtime/src/engine/serialization.rs` — OS triple accepted as linux/unknown; ISA flags checked

When loading a pre-compiled `.cwasm`, wasmtime's `check_compatible`
validates that the module's metadata matches the host.

**A `.cwasm` loaded at runtime is NOT covered by MRENCLAVE.** Enclave OS
loads apps over the wire after the enclave is measured. These checks catch a
**mismatched** artefact (wrong OS ABI, CPU features the enclave lacks); they
are **no defence against a hostile one**: a crafted `.cwasm` declares whatever
triple and flags it likes in its own header, and its native code runs inside
the enclave. Trust in the artefact must come from the embedder's load path,
before deserialization. (Earlier versions of this fork skipped both checks on the claim
that MRENCLAVE covered the artefact; that was wrong for runtime-loaded apps.)

#### OS triple

The AOT compilers target `x86_64-unknown-linux-gnu` (System V ABI, the ABI
the enclave uses) and embed that triple in the `.cwasm`. The enclave engine
reports the Teaclave target, so the upstream equality check would refuse
every module. On Teaclave the fork accepts exactly `linux` or `unknown` and
refuses any other OS: a Windows-ABI artefact, for example, would corrupt
wasm/host calls. Architecture must still match.

#### ISA flags (cf. [wasmtime #3897](https://github.com/bytecodealliance/wasmtime/issues/3897))

Cranelift embeds the CPU features it compiled for (SSE4.2, AVX2, BMI2,
AVX-512, ...) in the `.cwasm`. The check runs unchanged in SGX: code for a
feature the enclave cannot execute would raise `#UD` in the code pool and
abort the whole enclave (every app on it), so refusing the load is the right
outcome. Inside the enclave, `detect_host_feature` uses Teaclave's
`is_x86_feature_detected!`, which does not execute CPUID in the enclave: it
reads the trts CPU-feature cache, filled from CPUID by the untrusted runtime
and masked by the enclave's XFRM. A feature the cache reports absent is one
the enclave cannot use. A flag the cache cannot test (`avxvnni`, see 5.)
refuses the module.

The AOT compilers must therefore not target features the fleet's enclaves
lack (pin the Cranelift ISA flags in the builders rather than inheriting the
build machine's).

### 2. `crates/wasmtime/src/profiling_agent.rs` — Disable perfmap

The `perfmap` profiling agent writes JIT symbol maps to
`/tmp/perf-<pid>.map` for Linux `perf` integration. This requires
`std::fs` and `/tmp` — neither exists in SGX.

```rust
all(unix, feature = "std", not(target_vendor = "teaclave")) => {
    mod perfmap;
```

Without this, compilation fails because `std::fs::File::create` resolves
to Teaclave's stub.

### 3. `crates/wasmtime/src/runtime/debug.rs` — `abort` → `panic`

The `abort_on_republish_error` function calls `std::process::abort()` when
re-publishing executable code (after GDB breakpoint editing) fails. In
SGX, `abort()` is not available — the enclave does not own the process.

A Teaclave-specific variant uses `panic!()` instead:

```rust
#[cfg(all(feature = "std", target_vendor = "teaclave"))]
fn abort_on_republish_error(e: crate::Error) -> ! {
    panic!("abort: failed to re-publish executable code");
}
```

This code path should never be hit in production (it relates to GDB
breakpoint editing, which doesn't happen inside SGX).

### 4. `crates/wasmtime/src/runtime/store.rs` — `abort` → `panic`

`StoreOpaque` handles invalid trap faults by printing a diagnostic to
stderr and calling `std::process::abort()`. Same issue — `abort()` and
`eprintln!` are not available in SGX.

A Teaclave-specific branch panics with the PC and faulting address:

```rust
target_vendor = "teaclave" => {
    let _ = pc;
    panic!("wasmtime: invalid fault at pc=0x{:x}, addr=0x{:x}", pc, addr);
}
```

### 5. `crates/wasmtime/src/config.rs` — Host feature detection: no `avxvnni`, BMI from SGX's `bmi` bit

`detect_host_feature` asks `std::is_x86_feature_detected!("avxvnni")`
(added upstream in v48). Teaclave's `is_x86_feature_detected!` reads the
Intel SGX SDK's fixed CPU-feature bitmask, which has no AVX-VNNI bit, so
the macro rejects the name at compile time. The arm is compiled out for
Teaclave, so `avxvnni` is "cannot determine" and a module compiled with
AVX-VNNI is refused by the ISA-flags check (see 1. above).

Teaclave's macro answers `false` for `"bmi1"` and `"bmi2"`, which made every
module compiled with BMI (x86-64-v3) refused on load (found on the first
wasmtime 51 SGX roll). The SDK's cache has one BMI bit, set only when CPUID
reports both BMI1 (leaf 7 EBX bit 3) and BMI2 (bit 8), exposed as `"bmi"`; on
Teaclave both flags read it.

---

## Change group 3 — Fibers (`async` feature)

Enclave OS runs each guest call on a wasmtime fiber so that an async host
function (e.g. an outbound fetch) can suspend the guest mid-call.

### `crates/fiber/src/lib.rs` — Use the `nostd` backend

`cfg(unix)` is true under Teaclave, so the backend selection would pick
the Unix backend (`mmap`/`mprotect` guard pages). A Teaclave arm placed
before `unix` selects the heap-backed `nostd` backend, which switches
stacks with the same x86_64 assembly as Unix:

```rust
target_vendor = "teaclave" => {
    mod nostd;
    use nostd as imp;
    mod stackswitch;
}
```

`nostd` stacks have **no guard page**. The embedder must size
`Config::async_stack_size` generously above `Config::max_wasm_stack`.

### `crates/fiber/Cargo.toml` — No `rustix` on Teaclave

Same reason as for `crates/wasmtime`: no system calls inside an enclave. Since v51 the
`rustix`/`libc` dependencies are optional behind the fiber crate's `std` feature; the
fork keeps them optional and only narrows the target to non-Teaclave unix.

---

## Summary

| File | Group | Change | Reason |
|------|-------|--------|--------|
| `Cargo.toml` | 1 | `sgx` feature; exclude `memfd`/`rustix` | No `memfd_create` or syscalls in SGX |
| `build.rs` | 1 | Exclude Teaclave from `supported_os` | Prevent `sys::unix` module selection |
| `runtime.rs` | 1 | Skip `pub mod unix` for Teaclave | Unix extensions use unavailable APIs |
| `sys/mod.rs` | 1 | Route Teaclave → `sys::custom` | Core change: use C API backend |
| `serialization.rs` | 2 | OS triple: accept linux/unknown only | Compiler = linux-gnu, enclave = teaclave |
| `profiling_agent.rs` | 2 | Disable perfmap | No filesystem in SGX |
| `debug.rs` | 2 | `abort` → `panic` | No `std::process::abort` in SGX |
| `store.rs` | 2 | `abort` → `panic` | No `std::process::abort` in SGX |
| `config.rs` | 2 | No `avxvnni` host detection; BMI1/BMI2 from `bmi` | SGX SDK feature bitmask |
| `fiber/src/lib.rs` | 3 | Route Teaclave → `nostd` fibers | No `mmap`/`mprotect` in SGX |
| `fiber/Cargo.toml` | 3 | Exclude `rustix` | No syscalls in SGX |

All changes are conditional on `target_vendor = "teaclave"`. Normal
wasmtime builds are completely unaffected.

---

## Maintaining the fork — rebasing onto a new upstream release

The fork is deliberately kept as **one commit on top of an upstream release
tag**, never a merge. To move to a newer upstream wasmtime release:

```bash
git remote add upstream https://github.com/bytecodealliance/wasmtime.git
git fetch upstream tag vXX.Y.Z --no-tags

# Replay the single SGX commit onto the new release tag.
git checkout -B sgx vXX.Y.Z
git cherry-pick -x <previous sgx tip>     # resolve conflicts in the 11 gated files

# Sign, then force-push the rebased branch.
git commit --amend -S            # keep it GPG-signed
git push --force-with-lease origin sgx

# Cut the next Privasys release tag and push it.
git tag -s privasys-vA.B.C -m "wasmtime fork rebased onto upstream vXX.Y.Z"
git push origin privasys-vA.B.C
```

Then bump `enclave-os-mini` to the new tag (`tag = "privasys-vA.B.C"` in the
three `wasmtime = { git = ... }` entries), regenerate the lockfiles, rebuild
the enclave, and re-pin the enclave's MRENCLAVE. Because this doc and the
`README.md` note are not compiled into any crate, editing them does not
change the enclave MRENCLAVE.
