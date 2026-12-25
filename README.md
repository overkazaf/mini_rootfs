<div align="center">

# mini_rootfs

**Container-Free Minimal Linux/Android Rootfs & From-Scratch Pure-C ELF64 Dynamic Linker for Embedded Firmware Emulation & Native `.so` Sandboxing**

**[English](./README.md)** | **[简体中文](./README_CN.md)** · **[🌐 Live Documentation](https://overkazaf.github.io/mini_rootfs/)**

[![Stars](https://img.shields.io/github/stars/overkazaf/mini_rootfs?style=flat-square&color=58a6ff)](https://github.com/overkazaf/mini_rootfs/stargazers)
[![Language](https://img.shields.io/badge/Language-Pure_C_(C11)-A8B9CC?style=flat-square&logo=c&logoColor=black)](./linux/src/linker.c)
[![Platform](https://img.shields.io/badge/Platform-Linux_x86__64_%7C_Android_NDK-3DDC84?style=flat-square&logo=linux&logoColor=black)](./Makefile)
[![Docs](https://img.shields.io/badge/Docs-GitHub_Pages-2ea44f?style=flat-square&logo=github)](https://overkazaf.github.io/mini_rootfs/)
[![Last Commit](https://img.shields.io/github/last-commit/overkazaf/mini_rootfs?style=flat-square&color=58a6ff)](https://github.com/overkazaf/mini_rootfs/commits/main)
[![License](https://img.shields.io/github/license/overkazaf/mini_rootfs?style=flat-square&color=58a6ff)](./LICENSE)

</div>

---

## Why `mini_rootfs`?

In embedded firmware reverse engineering, protocol analysis, and DRM security research, you frequently need to execute exported functions inside opaque Linux or Android shared libraries (`.so`) **at native CPU speed** — without booting a full Android VM, pulling 400 MB container images, or absorbing 20–50× instruction-translation overhead from CPU emulators.

`mini_rootfs` strips an execution environment down to what a dynamic binary actually needs: **an isolated minimal root filesystem layout (`bin/`, `lib/`, `etc/`) paired with a clean-room, ~1,200-LOC Bionic-inspired ELF64 dynamic linker written in pure C**.

- **Zero-Container User-Space ELF64 Linker (`linux/`)** — Implements `mini_dlopen`, `mini_dlsym`, `mini_dlclose`, and `mini_dlerror` from scratch: two-phase `mmap` virtual address reservation, `PT_LOAD` segment mapping with `load_bias`, `.bss` page zeroing, `PT_DYNAMIC` symbol/hash resolution (`DT_HASH` + `DT_GNU_HASH` Bloom filter), `R_X86_64_*` GOT/PLT relocations, and `DT_INIT` / `DT_INIT_ARRAY` lifecycle hooks.
- **Dual Linux & Android NDK Rootfs Harness (`android/`)** — Builds both native Linux test harnesses and cross-compiled Android rootfs bundles (`arm64-v8a`, `armeabi-v7a`, `x86_64`, `x86`) ready for `adb push` or rootless `chroot` execution via [`sidecar`](https://github.com/overkazaf/sidecar).
- **Length-Prefixed Binary RPC Reference (`demo/`)** — Ships a zero-dependency TCP server/client (`CMD[1B] | LEN[2B BE] | PAYLOAD`) demonstrating how to expose sandboxed `.so` routines as high-throughput localhost microservices (the architectural pattern powering [`aria`](https://github.com/overkazaf/aria)).
- **100% Auditable Under `gdb` & `valgrind`** — Every segment mapping, symbol lookup, and relocation write is logged with microsecond timestamps and can be single-stepped natively.

---

## Architecture & ELF64 Dynamic Linking Pipeline

```mermaid
flowchart TD
    subgraph Input["Target Artifacts"]
        SO["Target Shared Object (.so)<br/>ELF64 DYN / Android NDK Binary"]
    end

    subgraph Backends["mini_rootfs Dual Execution Modes"]
        direction LR
        AND["android/ Rootfs Harness<br/>System dlopen/dlsym + init.sh<br/>arm64-v8a | armeabi-v7a | x86_64 | x86"]
        LIN["linux/ Custom Bionic-Style Linker<br/>mini_linker (~1.2K LOC Pure C)"]
    end

    subgraph Pipeline["Custom ELF64 Loader Pipeline (linux/src/linker.c)"]
        P1["1. elf_open()<br/>Verify 0x7F 'E' 'L' 'F', ELFCLASS64, ET_DYN"]
        P2["2. Two-Phase mmap()<br/>Reserve contiguous span (PROT_NONE)<br/>Compute load_bias = base - min_vaddr"]
        P3["3. Map PT_LOAD Segments<br/>MAP_FIXED per segment (PF_R/W/X)<br/>Zero-fill tail & anonymous .bss pages"]
        P4["4. Parse PT_DYNAMIC<br/>DT_SYMTAB, DT_STRTAB, DT_HASH, DT_GNU_HASH,<br/>DT_RELA, DT_JMPREL, DT_INIT_ARRAY"]
        P5["5. linker_relocate()<br/>Patch R_X86_64_RELATIVE, GLOB_DAT,<br/>JUMP_SLOT, R_X86_64_64, COPY"]
        P6["6. Constructors & Dispatch<br/>Invoke DT_INIT + DT_INIT_ARRAY<br/>Expose handle via mini_dlsym()"]
    end

    subgraph Ecosystem["Production Microservice Integration"]
        RPC["demo/ Binary TCP Framing<br/>CMD(1B) + LEN(2B) + PAYLOAD"]
        SC["sidecar<br/>Rootless User-Namespace Chroot Supervisor"]
        ARIA["aria<br/>Hi-Res ALAC / FairPlay HTTP API Service"]
    end

    SO --> AND
    SO --> LIN
    LIN --> P1 --> P2 --> P3 --> P4 --> P5 --> P6
    AND --> SC
    P6 --> RPC --> SC --> ARIA
```

<div align="center">
  <img src="docs/arch_overview.png" alt="mini_rootfs Architecture Overview" width="700"/>
</div>

---

## Benchmark vs. OSS Ecosystem

How `mini_rootfs` compares with standard embedded rootfs builders, sandboxes, and binary emulation frameworks:

| Dimension | `mini_rootfs` | `Buildroot` | `toybox` | `bubblewrap` (`bwrap`) | `Unidbg` / `QEMU-user` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Primary Focus** | Minimal `.so` rootfs + custom C ELF64 loader | Full embedded Linux OS & cross-toolchain builder | All-in-one static POSIX userland utilities | Unprivileged Linux namespace/mount sandbox | Cross-ISA CPU & Android syscall emulation |
| **Custom ELF Linker** | **Yes (`soinfo_t`, GNU hash, RELA/PLT in ~1.2K LOC C)** | No (builds glibc/musl/uClibc) | No (userland CLI applets) | No (uses host/rootfs `ld-linux.so`) | Yes (Java/C emulated loader) |
| **Build Time** | **< 1 second (`make all`)** | 15 – 90+ minutes | ~5 – 15 seconds | ~5 seconds (Meson/Ninja) | Minutes (Maven/JVM or CMake) |
| **Artifact Footprint** | **~35 KB binary + target `.so` only** | Tens of MBs to GBs (kernel + rootfs image) | ~600 KB – 1 MB static binary | ~50 KB binary + external rootfs | ~50–200 MB JVM / emulator runtime |
| **Execution Speed** | **1.0× native CPU speed** | 1.0× native (target board/VM) | 1.0× native | 1.0× native | 0.02× – 0.2× (JIT / TCG translation) |
| **Kernel / Root Deps** | **None (pure user-space `mmap`)** | Loopback / fakeroot / target boot | None | `CLONE_NEWUSER` + `CLONE_NEWNS` | None (user-space emulation) |
| **GDB / Valgrind Audit** | **Direct (`make -C linux debug` / `valgrind`)** | Target gdbserver required | Direct | Namespace `ptrace` constraints | Guest stub or Java debugger only |
| **Ideal Workload** | Black-box `.so` harness, linker internals, DRM/RE microservices | Production IoT firmware images | Minimal shell utilities inside rootfs | Process/filesystem isolation (see [`sidecar`](https://github.com/overkazaf/sidecar)) | Cross-architecture (`ARM` on `x86`) analysis |

> **Tip:** Need unprivileged `CLONE_NEWUSER | CLONE_NEWPID` chroot isolation, PTY log streaming, and TCP port readiness around a rootfs built with `mini_rootfs`? Pair it directly with **[`sidecar`](https://github.com/overkazaf/sidecar)**.

---

## Repository Layout

```text
mini_rootfs/
├── Makefile                        # Unified multi-target build entrypoint
├── linux/                          # Custom from-scratch ELF64 dynamic linker (Bionic-style)
│   ├── Makefile                    # Builds mini_linker + lib/test_lib.so + gdb/valgrind targets
│   ├── lib/
│   │   ├── elf.h                   # Standalone ELF64 type & constant definitions
│   │   ├── elf_parser.h            # Header/segment/section inspection API
│   │   ├── linker.h                # soinfo_t & core dynamic linker state machine
│   │   ├── mini_dlfcn.h            # Public mini_dlopen / mini_dlsym / mini_dlclose API
│   │   └── log.h                   # Timestamped leveled logger
│   ├── src/
│   │   ├── elf_parser.c            # mmap-backed ELF64 header validator & dumper
│   │   ├── linker.c                # PT_LOAD mapper, GNU/ELF hash lookup, RELA/PLT relocator
│   │   ├── dlfcn.c                 # POSIX dlfcn-compatible wrapper
│   │   └── log.c                   # Colorized millisecond delta logging
│   └── test/
│       ├── main.c                  # End-to-end loader verification suite
│       └── test_lib.c              # Sample shared library (constructors, globals, functions)
├── android/                        # Android NDK & native multi-.so rootfs harness
│   ├── Makefile                    # Native gcc & Android NDK Clang cross-compile + rootfs packager
│   ├── init.sh                     # /system/bin/sh rootfs bootstrap script
│   └── src/
│       ├── main.c                  # Batch multi-library dlopen/dlsym harness
│       ├── demo.c                  # Shared library 1 (libdemo.so)
│       └── demo2.c                 # Shared library 2 (libdemo2.so)
├── demo/                           # Length-prefixed binary TCP RPC server & client
│   ├── Makefile                    # Builds out/server & out/client + automated smoke test
│   └── src/
│       ├── protocol.h              # Packed 3-byte header (CMD + BE uint16 LEN) + opcodes
│       ├── server.c                # TCP daemon on port 8888 (ECHO/TIME/INFO/CALC/PING)
│       └── client.c                # Interactive (-i) & single-shot (-c) RPC client
├── docs/                           # Interactive GitHub Pages site, ELF reference, FAQ & diagrams
└── ROOTFS_IMPLEMENTATION_GUIDE.md  # Deep-dive engineering narrative (QEMU → Unicorn → Unidbg → Native Linker)
```

---

## Quick Start

### Prerequisites

- **Linux (`x86_64`)** with `gcc` (`build-essential`) and `make`
- *(Optional)* **Android NDK** (r21+) for cross-compiling `arm64-v8a` / `armeabi-v7a` / `x86_64` / `x86` device binaries
- *(Optional)* `gdb`, `valgrind`, and `binutils` (`readelf`, `nm`, `objdump`) for ELF inspection

### 1. Clone & Build Everything

```bash
git clone https://github.com/overkazaf/mini_rootfs.git
cd mini_rootfs

# Build Linux custom ELF64 linker, Android native harness, and TCP RPC demo
make all
```

### 2. Run the From-Scratch ELF64 Dynamic Linker (`linux/`)

```bash
make linux-run
```

Verified output on Ubuntu 24.04 (`x86_64`):

```text
[INFO] [main.c:58] --- Loading library ---
[INFO] [linker.c:840] [linker] Loading: lib/test_lib.so
[INFO] [linker.c:908] [linker] Base address: 0x7fccc0e19000, load_bias: 0x7fccc0e19000
[INFO] [linker.c:989] [linker] Loaded segment: vaddr=0x0, memsz=0x678, flags=R--
[INFO] [linker.c:989] [linker] Loaded segment: vaddr=0x1000, memsz=0x235, flags=R-X
[INFO] [linker.c:989] [linker] Loaded segment: vaddr=0x2000, memsz=0x22c, flags=R--
[INFO] [linker.c:989] [linker] Loaded segment: vaddr=0x3de8, memsz=0x248, flags=RW-
[INFO] [linker.c:1129] [linker] Calling DT_INIT for lib/test_lib.so
[INFO] [linker.c:1135] [linker] Calling DT_INIT_ARRAY (2 entries) for lib/test_lib.so
[test_lib] Constructor called (count=1)
[INFO] [main.c:77] add(10, 20) = 30
[INFO] [main.c:87] multiply(6, 7) = 42
[INFO] [main.c:97] get_message() = "Hello from mini linker!"
[test_lib] Hello, Mini Linker!
[INFO] [main.c:116] factorial(5) = 120
[INFO] [main.c:126] global_counter = 42 -> 100
[test_lib] Destructor called
[INFO] [main.c:144]   Test completed successfully!
```

### 3. Build & Cross-Compile the Android Rootfs Harness (`android/`)

```bash
# Run locally on Linux host
make android-run

# Cross-compile for Android arm64-v8a device (API 21+)
make android-cross ANDROID_ABI=arm64-v8a ANDROID_API=21 NDK_PATH=/path/to/android-ndk

# Assemble Android rootfs directory & push via ADB
make -C android rootfs NDK_PATH=/path/to/android-ndk
adb push android/out/android/ /data/local/tmp/rootfs
adb shell "cd /data/local/tmp/rootfs && ./loader"
```

### 4. Run the Binary TCP Microservice Demo (`demo/`)

```bash
# Terminal 1 — start binary protocol server (default port 8888)
make demo-run-server PORT=8888

# Terminal 2 — run automated ping / echo / time / arithmetic RPC smoke tests
make -C demo test PORT=8888

# Or connect interactively
./demo/out/client -h 127.0.0.1 -p 8888 -i
```

---

## C API, Relocation & Build Reference

### `mini_dlfcn.h` — Public Dynamic Loading API

```c
#include "linker.h"
#include "mini_dlfcn.h"

int main(void) {
    linker_init();

    void *handle = mini_dlopen("lib/test_lib.so", MINI_RTLD_NOW);
    if (!handle) {
        fprintf(stderr, "load error: %s\n", mini_dlerror());
        return 1;
    }

    typedef int (*fn_add_t)(int, int);
    fn_add_t fn_add = (fn_add_t)mini_dlsym(handle, "add");
    printf("add(10, 20) = %d\n", fn_add(10, 20));

    mini_dlclose(handle);  // Runs DT_FINI_ARRAY (reverse order) + DT_FINI + munmap()
    return 0;
}
```

| Function / Macro | Signature / Value | Description |
| :--- | :--- | :--- |
| `linker_init` | `void linker_init(void)` | Zero-initializes global `soinfo_t` loaded-library list and error buffer |
| `mini_dlopen` | `void* mini_dlopen(const char *path, int flags)` | Maps `PT_LOAD` segments, resolves `PT_DYNAMIC`, applies relocations, runs constructors |
| `mini_dlsym` | `void* mini_dlsym(void *handle, const char *symbol)` | Resolves symbol via `DT_GNU_HASH` / `DT_HASH` / linear scan (or `MINI_RTLD_DEFAULT` global scope) |
| `mini_dlclose` | `int mini_dlclose(void *handle)` | Decrements `ref_count`; invokes `DT_FINI_ARRAY` + `DT_FINI` and unmaps memory when zero |
| `mini_dlerror` | `const char* mini_dlerror(void)` | Returns and clears last human-readable linker error string |
| `MINI_RTLD_NOW` | `0x0002` | Eagerly bind symbols during `mini_dlopen` |
| `MINI_RTLD_GLOBAL` | `0x0100` | Export loaded library symbols to subsequent global lookups |
| `MINI_RTLD_DEFAULT` | `((void*)0)` | Search across all loaded `soinfo_t` instances, falling back to host `dlsym(RTLD_DEFAULT)` |

### Supported ELF64 Relocation Types (`linux/src/linker.c`)

| Relocation Type | Formula | Target Section | Purpose |
| :--- | :--- | :--- | :--- |
| `R_X86_64_RELATIVE` | `B + A` | `.rela.dyn` | Position-independent base-relative pointer fixup (`load_bias + r_addend`) |
| `R_X86_64_GLOB_DAT` | `S` | `.rela.dyn` (GOT) | Global Offset Table data symbol address binding |
| `R_X86_64_JUMP_SLOT` | `S` | `.rela.plt` (`.got.plt`) | Procedure Linkage Table external function binding |
| `R_X86_64_64` | `S + A` | `.rela.dyn` | Direct 64-bit absolute symbol reference + addend |
| `R_X86_64_COPY` | `memcpy(dst, S, sz)` | `.rela.dyn` | Copy initialized global data object from shared object |

*(Where `B` = `si->load_bias`, `S` = resolved symbol address, `A` = `rela->r_addend`.)*

### Makefile Targets & Build Variables

| Command | Target Scope | Description |
| :--- | :--- | :--- |
| `make all` | Root | Builds `linux`, `android` (native), and `demo` |
| `make linux` / `make linux-run` | `linux/` | Compiles `mini_linker` + `lib/test_lib.so` and runs loader test suite |
| `make -C linux valgrind` | `linux/` | Audits `mini_linker` for memory leaks with `--leak-check=full` |
| `make -C linux readelf` / `nm` / `objdump` | `linux/` | Inspects ELF headers, dynamic symbols, and disassembly of `test_lib.so` |
| `make android` / `make android-run` | `android/` | Builds and executes native multi-`.so` loader (`libdemo.so`, `libdemo2.so`) |
| `make android-cross` | `android/` | Cross-compiles via NDK Clang (`ANDROID_ABI`, `ANDROID_API`, `NDK_PATH`) |
| `make demo` / `make -C demo test` | `demo/` | Builds TCP binary protocol server/client and executes RPC smoke test |
| `make clean` | Root | Cleans build artifacts across `linux/`, `android/`, and `demo/` |

---

## Companion Ecosystem Trilogy

`mini_rootfs` is the foundational layer of a three-part Linux systems & lossless audio engineering stack:

| Repository | Layer | Role |
| :--- | :--- | :--- |
| **[`mini_rootfs`](https://github.com/overkazaf/mini_rootfs)** *(this repo)* | **ELF Loader & Minimal Rootfs** | Pure-C Bionic-style ELF64 dynamic linker (`mini_dlopen`/`mini_dlsym`), minimal Linux/Android rootfs assembly, and binary TCP RPC framing |
| **[`sidecar`](https://github.com/overkazaf/sidecar)** | **Rootless Namespace Supervisor** | 35 KB pure-C unprivileged `CLONE_NEWUSER \| CLONE_NEWPID` chroot launcher with PTY line-buffered output, 50 ms `--wait-ports` readiness probes, and `SIGUSR1` zero-downtime restart |
| **[`aria`](https://github.com/overkazaf/aria)** | **Lossless Audio HTTP API** | Clean-room Python Apple Music REST service & CLI delivering AAC 256k and Hi-Res ALAC (24-bit / up to 192 kHz) at 15.3 MB/s via full-duplex pipelined TCP RPC to `sidecar` |

### Deep-Dive Documentation

- **[🌐 Interactive Documentation & ELF Pipeline Showcase](https://overkazaf.github.io/mini_rootfs/)**
- **[`ROOTFS_IMPLEMENTATION_GUIDE.md`](./ROOTFS_IMPLEMENTATION_GUIDE.md)** — Engineering journey from QEMU / Unicorn / Unidbg to native ELF loading and server-side DRM library execution
- **[`docs/ELF_REFERENCE.md`](./docs/ELF_REFERENCE.md)** — Byte-level ELF64 header, program header, dynamic tag, and relocation reference
- **[`docs/FAQ.md`](./docs/FAQ.md)** — Troubleshooting segment alignment, symbol visibility, and Android Bionic compatibility

---

## License

Released under the [MIT License](./LICENSE).
