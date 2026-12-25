<div align="center">

# mini_rootfs

**无容器极简 Linux/Android Rootfs 构建器与纯 C 从零实现的 ELF64 动态链接器 —— 面向嵌入式固件仿真与原生 `.so` 沙箱执行**

**[English](./README.md)** | **[简体中文](./README_CN.md)** · **[🌐 在线技术文档](https://overkazaf.github.io/mini_rootfs/)**

[![Stars](https://img.shields.io/github/stars/overkazaf/mini_rootfs?style=flat-square&color=58a6ff)](https://github.com/overkazaf/mini_rootfs/stargazers)
[![Language](https://img.shields.io/badge/Language-Pure_C_(C11)-A8B9CC?style=flat-square&logo=c&logoColor=black)](./linux/src/linker.c)
[![Platform](https://img.shields.io/badge/Platform-Linux_x86__64_%7C_Android_NDK-3DDC84?style=flat-square&logo=linux&logoColor=black)](./Makefile)
[![Docs](https://img.shields.io/badge/Docs-GitHub_Pages-2ea44f?style=flat-square&logo=github)](https://overkazaf.github.io/mini_rootfs/)
[![Last Commit](https://img.shields.io/github/last-commit/overkazaf/mini_rootfs?style=flat-square&color=58a6ff)](https://github.com/overkazaf/mini_rootfs/commits/main)
[![License](https://img.shields.io/github/license/overkazaf/mini_rootfs?style=flat-square&color=58a6ff)](./LICENSE)

</div>

---

## 为什么构建 `mini_rootfs`？

在嵌入式固件逆向、私有协议分析与 DRM 安全研究中，我们经常需要在**不了解目标 `.so` 内部算法细节的前提下，以原生 CPU 速度黑盒调用其导出函数**——同时避免启动笨重的 Android 虚拟机、拉取数百 MB 的 Docker 镜像，或承受 CPU 指令集模拟器（QEMU / Unicorn / Unidbg）带来的 20～50 倍性能损耗。

`mini_rootfs` 将动态二进制运行环境剥离到最核心的本质：**极简根文件系统目录结构（`bin/`、`lib/`、`etc/`） + 约 1,200 行纯 C 从零编写的仿 Android Bionic ELF64 动态链接器**。

- **零容器纯用户态 ELF64 动态链接器 (`linux/`)** — 从零实现 `mini_dlopen`、`mini_dlsym`、`mini_dlclose` 与 `mini_dlerror`：包含两阶段 `mmap` 连续虚拟地址预留、`PT_LOAD` 段按页对齐映射与 `load_bias` 计算、`.bss` 段清零与匿名页补齐、`PT_DYNAMIC` 动态段解析（支持 `DT_HASH` 与 `DT_GNU_HASH` 布隆过滤器加速查找）、`R_X86_64_*` GOT/PLT 重定位修补，以及 `DT_INIT` / `DT_INIT_ARRAY` 构造与析构生命周期管理。
- **Linux 原生与 Android NDK 双模 Rootfs 载荷 (`android/`)** — 同时支持宿主机快速原生测试与 Android NDK 多架构交叉编译（`arm64-v8a`、`armeabi-v7a`、`x86_64`、`x86`），一键打包极简 Android rootfs，既可通过 `adb push` 真机验证，也可直接交由 [`sidecar`](https://github.com/overkazaf/sidecar) 在无 root 的 Linux 用户命名空间内沙箱启动。
- **定长头部二进制 TCP 微服务底座 (`demo/`)** — 内置零依赖二进制协议服务端与客户端（`CMD[1B] | LEN[2B 网络字节序] | PAYLOAD`），展示如何将沙箱内的 `.so` 调用封装为高吞吐本地 RPC 服务（这一架构直接支撑了 [`aria`](https://github.com/overkazaf/aria) 的流式解密管线）。
- **原生 `gdb` 与 `valgrind` 全链路可审计** — 每一步段映射、符号解析与重定位写操作均带毫秒级时间戳日志，支持原生单步断点调试与零内存泄漏检查。

---

## 架构设计与 ELF64 动态加载流水线

```mermaid
flowchart TD
    subgraph Input["目标二进制载荷"]
        SO["目标共享库 (.so)<br/>ELF64 DYN / Android NDK 动态库"]
    end

    subgraph Backends["mini_rootfs 双执行后端"]
        direction LR
        AND["android/ Rootfs 加载器<br/>系统 dlopen/dlsym + init.sh<br/>arm64-v8a | armeabi-v7a | x86_64 | x86"]
        LIN["linux/ 自定义仿 Bionic 链接器<br/>mini_linker (~1.2K 行纯 C)"]
    end

    subgraph Pipeline["自定义 ELF64 动态链接流水线 (linux/src/linker.c)"]
        P1["1. elf_open()<br/>校验 0x7F 'E' 'L' 'F' 魔数、ELFCLASS64、ET_DYN"]
        P2["2. 两阶段 mmap() 地址预留<br/>PROT_NONE 预留连续虚拟地址空间<br/>计算 load_bias = base - min_vaddr"]
        P3["3. PT_LOAD 段映射与 BSS 初始化<br/>MAP_FIXED 按段设置 PF_R/W/X 权限<br/>文件尾页内清零 + 跨页匿名 .bss 映射"]
        P4["4. 解析 PT_DYNAMIC 动态段<br/>提取 DT_SYMTAB, DT_STRTAB, DT_HASH,<br/>DT_GNU_HASH, DT_RELA, DT_JMPREL"]
        P5["5. linker_relocate() 重定位修补<br/>修补 R_X86_64_RELATIVE, GLOB_DAT,<br/>JUMP_SLOT, R_X86_64_64, COPY"]
        P6["6. 构造函数与符号分发<br/>顺序执行 DT_INIT + DT_INIT_ARRAY<br/>通过 mini_dlsym() 暴露函数指针"]
    end

    subgraph Ecosystem["生产级微服务协同生态"]
        RPC["demo/ 二进制 TCP 协议<br/>CMD(1B) + LEN(2B) + PAYLOAD"]
        SC["sidecar<br/>无 Root 用户命名空间 Chroot 守护启动器"]
        ARIA["aria<br/>Hi-Res ALAC / FairPlay 无损音频 HTTP 服务"]
    end

    SO --> AND
    SO --> LIN
    LIN --> P1 --> P2 --> P3 --> P4 --> P5 --> P6
    AND --> SC
    P6 --> RPC --> SC --> ARIA
```

<div align="center">
  <img src="docs/arch_overview.png" alt="mini_rootfs 架构总览" width="700"/>
</div>

---

## 开源生态横向对比 (Benchmark Matrix)

将 `mini_rootfs` 与主流嵌入式 Rootfs 构建系统、沙箱工具及二进制模拟框架进行对比：

| 对比维度 | `mini_rootfs` | `Buildroot` | `toybox` | `bubblewrap` (`bwrap`) | `Unidbg` / `QEMU-user` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **核心定位** | 极简 `.so` Rootfs + 纯 C 自定义 ELF64 链接器 | 完整嵌入式 Linux 系统与交叉工具链构建器 | 单一静态二进制 POSIX 基础命令集 | 非特权 Linux 命名空间与挂载隔离沙箱 | 跨架构 CPU 指令翻译与 Android 运行时模拟 |
| **自定义 ELF 链接器** | **内置（约 1.2K 行纯 C 实现 `soinfo_t`、GNU Hash、RELA/PLT）** | 无（编译 glibc/musl/uClibc） | 无（用户态命令行工具集） | 无（依赖宿主机或镜像内 `ld-linux.so`） | 内置（Java / C 模拟态加载器） |
| **构建耗时** | **< 1 秒 (`make all`)** | 15 ～ 90+ 分钟 | 约 5 ～ 15 秒 | 约 5 秒 (Meson/Ninja) | 数分钟 (Maven/JVM 或 CMake) |
| **产物体积** | **~35 KB 可执行文件 + 目标 `.so`** | 数十 MB 至数 GB 系统镜像 | ~600 KB – 1 MB 静态二进制 | ~50 KB 二进制 + 外部 Rootfs | ~50–200 MB JVM / 模拟器运行时 |
| **执行性能** | **1.0× 原生 CPU 满速执行** | 1.0× 原生（目标开发板/VM） | 1.0× 原生 | 1.0× 原生 | 0.02× – 0.2×（指令翻译开销大） |
| **内核特权依赖** | **零特权（纯用户态 `mmap`）** | 镜像打包需 fakeroot / 设备引导 | 零特权 | 依赖 `CLONE_NEWUSER` + `CLONE_NEWNS` | 零特权（纯用户态模拟） |
| **GDB / Valgrind 调试** | **原生直接附加 (`make -C linux debug` / `valgrind`)** | 需配置远程 `gdbserver` | 原生直接附加 | 受命名空间 `ptrace` 限制 | 仅限 GDB stub 或 Java 层调试 |
| **最佳适用场景** | 黑盒 `.so` 高并发调用、链接器原理研究、DRM 解密微服务 | 量产 IoT 硬件固件镜像制作 | 极简 Rootfs 内部 Shell 工具填充 | 进程与文件系统级沙箱隔离（参见 [`sidecar`](https://github.com/overkazaf/sidecar)） | 跨指令集（如 `x86` 跑 `ARM`）算法分析 |

> **最佳实践：** 当你需要将 `mini_rootfs` 打包的动态库环境放到无 root 权限的 Linux 服务器上隔离运行，并获得 PTY 实时日志、端口就绪探测与崩溃自愈能力时，可直接搭配 **[`sidecar`](https://github.com/overkazaf/sidecar)** 使用。

---

## 目录结构

```text
mini_rootfs/
├── Makefile                        # 顶层统一多平台构建入口
├── linux/                          # 纯 C 从零实现的仿 Bionic ELF64 动态链接器
│   ├── Makefile                    # 构建 mini_linker + lib/test_lib.so 及 gdb/valgrind 目标
│   ├── lib/
│   │   ├── elf.h                   # ELF64 结构体与常量定义
│   │   ├── elf_parser.h            # ELF 头/程序头/节头解析接口
│   │   ├── linker.h                # soinfo_t 结构与动态链接器状态机定义
│   │   ├── mini_dlfcn.h            # 自定义 mini_dlopen / mini_dlsym / mini_dlclose API
│   │   └── log.h                   # 带毫秒时间差的分级彩色日志接口
│   ├── src/
│   │   ├── elf_parser.c            # 基于 mmap 的 ELF64 校验与元数据转储
│   │   ├── linker.c                # PT_LOAD 映射、GNU/ELF 哈希查找、RELA/PLT 重定位核心
│   │   ├── dlfcn.c                 # POSIX dlfcn 风格封装层
│   │   └── log.c                   # 日志实现
│   └── test/
│       ├── main.c                  # 动态链接器完整端到端测试程序
│       └── test_lib.c              # 测试共享库（含 constructor/destructor、全局变量、导出函数）
├── android/                        # Android NDK 交叉编译与多 .so Rootfs 加载器
│   ├── Makefile                    # 支持 native 本地编译、NDK 交叉编译与 rootfs 打包
│   ├── init.sh                     # /system/bin/sh Rootfs 启动脚本
│   └── src/
│       ├── main.c                  # 批量加载多个 .so 并解析调用符号的加载器
│       ├── demo.c                  # 示例共享库 1 (libdemo.so)
│       └── demo2.c                 # 示例共享库 2 (libdemo2.so)
├── demo/                           # 定长帧头二进制 TCP RPC 服务端与客户端
│   ├── Makefile                    # 编译 out/server 与 out/client + 自动化测试目标
│   └── src/
│       ├── protocol.h              # 3 字节紧凑协议头 (CMD + 2B 网络序长度) 与命令枚举
│       ├── server.c                # TCP 守护进程（默认端口 8888，支持 ECHO/TIME/INFO/CALC/PING）
│       └── client.c                # 支持交互模式 (-i) 与单命令模式 (-c) 的客户端
├── docs/                           # GitHub Pages 交互式文档站点、ELF 参考手册、FAQ 与架构图
└── ROOTFS_IMPLEMENTATION_GUIDE.md  # 深度实战长文：从 QEMU / Unicorn / Unidbg 到原生 ELF 加载器与 FairPlay 解密
```

---

## 快速上手

### 环境要求

- **Linux (`x86_64`)**，已安装 `gcc`（`build-essential`）与 `make`
- *（可选）* **Android NDK**（r21+），用于交叉编译 `arm64-v8a` / `armeabi-v7a` / `x86_64` / `x86` 真机或模拟器载荷
- *（可选）* `gdb`、`valgrind`、`binutils`（`readelf`、`nm`、`objdump`）用于内存审计与 ELF 结构分析

### 1. 克隆与一键编译

```bash
git clone https://github.com/overkazaf/mini_rootfs.git
cd mini_rootfs

# 一键编译 Linux 自定义 ELF64 链接器、Android 本地加载器与 TCP RPC 演示项目
make all
```

### 2. 运行自定义 ELF64 动态链接器 (`linux/`)

```bash
make linux-run
```

Ubuntu 24.04 (`x86_64`) 实测输出：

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

### 3. 编译与交叉编译 Android Rootfs 载荷 (`android/`)

```bash
# 在 Linux 宿主机本地编译并测试多库加载
make android-run

# 使用 Android NDK 交叉编译 arm64-v8a 目标 (API 21+)
make android-cross ANDROID_ABI=arm64-v8a ANDROID_API=21 NDK_PATH=/path/to/android-ndk

# 组装 Android rootfs 目录并推送至设备验证
make -C android rootfs NDK_PATH=/path/to/android-ndk
adb push android/out/android/ /data/local/tmp/rootfs
adb shell "cd /data/local/tmp/rootfs && ./loader"
```

### 4. 运行二进制 TCP 微服务通信演示 (`demo/`)

```bash
# 终端 1 — 启动二进制协议服务端（默认监听 8888 端口）
make demo-run-server PORT=8888

# 终端 2 — 运行自动化 ping / echo / time / 算术计算 RPC 冒烟测试
make -C demo test PORT=8888

# 或启动交互式客户端会话
./demo/out/client -h 127.0.0.1 -p 8888 -i
```

---

## C API、重定位类型与构建目标速查表

### `mini_dlfcn.h` — 动态加载核心接口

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

    mini_dlclose(handle);  // 逆序执行 DT_FINI_ARRAY + DT_FINI 并通过 munmap 释放地址空间
    return 0;
}
```

| 函数 / 宏 | 签名 / 常量值 | 功能说明 |
| :--- | :--- | :--- |
| `linker_init` | `void linker_init(void)` | 初始化全局已加载库链表（`soinfo_list`）并清空错误状态缓冲区 |
| `mini_dlopen` | `void* mini_dlopen(const char *path, int flags)` | 完成 ELF 校验、`PT_LOAD` 映射、`PT_DYNAMIC` 解析、重定位及构造函数调用 |
| `mini_dlsym` | `void* mini_dlsym(void *handle, const char *symbol)` | 基于 `DT_GNU_HASH` / `DT_HASH` / 线性回退查找符号地址（支持 `MINI_RTLD_DEFAULT` 全局查找） |
| `mini_dlclose` | `int mini_dlclose(void *handle)` | 递减引用计数；归零时执行 `DT_FINI_ARRAY` 与 `DT_FINI` 析构并 `munmap` 卸载内存 |
| `mini_dlerror` | `const char* mini_dlerror(void)` | 获取并自动清除最近一次链接器错误信息（与标准 `dlerror()` 语义一致） |
| `MINI_RTLD_NOW` | `0x0002` | 加载阶段立即完成所有符号绑定与重定位 |
| `MINI_RTLD_GLOBAL` | `0x0100` | 将当前库导出符号加入全局可见符号搜索链 |
| `MINI_RTLD_DEFAULT` | `((void*)0)` | 遍历所有已加载 `soinfo_t` 查找符号，未命中时自动回退宿主机 `dlsym(RTLD_DEFAULT)` |

### 支持的 ELF64 重定位类型 (`linux/src/linker.c`)

| 重定位类型 | 计算公式 | 目标重定位表 | 作用说明 |
| :--- | :--- | :--- | :--- |
| `R_X86_64_RELATIVE` | `B + A` | `.rela.dyn` | 位置无关代码（PIC）基址相对偏移修正（`load_bias + r_addend`） |
| `R_X86_64_GLOB_DAT` | `S` | `.rela.dyn` (GOT) | 全局偏移表（GOT）外部数据符号地址绑定 |
| `R_X86_64_JUMP_SLOT` | `S` | `.rela.plt` (`.got.plt`) | 过程链接表（PLT）外部函数调用地址绑定 |
| `R_X86_64_64` | `S + A` | `.rela.dyn` | 64 位绝对符号地址引用修正 |
| `R_X86_64_COPY` | `memcpy(dst, S, sz)` | `.rela.dyn` | 将共享库中已初始化的全局对象内容拷贝至目标地址 |

*（其中 `B` = `si->load_bias` 加载偏移，`S` = 解析后的符号真实内存地址，`A` = `rela->r_addend` 加数。）*

### Makefile 构建与诊断命令速查

| 命令 | 作用域 | 说明 |
| :--- | :--- | :--- |
| `make all` | 根目录 | 一键编译 `linux`、`android`（本地模式）与 `demo` 三个子工程 |
| `make linux` / `make linux-run` | `linux/` | 编译 `mini_linker` 与 `lib/test_lib.so` 并运行完整动态链接测试 |
| `make -C linux valgrind` | `linux/` | 使用 `valgrind --leak-check=full` 对自定义链接器进行内存泄漏检查 |
| `make -C linux readelf` / `nm` / `objdump` | `linux/` | 查看测试共享库的 ELF 头、动态符号表与反汇编指令 |
| `make android` / `make android-run` | `android/` | 本地编译并运行多 `.so` 动态加载器（`libdemo.so`、`libdemo2.so`） |
| `make android-cross` | `android/` | 调用 NDK Clang 交叉编译 Android 二进制（支持 `ANDROID_ABI`、`ANDROID_API`、`NDK_PATH`） |
| `make demo` / `make -C demo test` | `demo/` | 编译二进制 TCP 服务端/客户端并执行自动化协议冒烟测试 |
| `make clean` | 根目录 | 清理 `linux/`、`android/` 与 `demo/` 所有构建产物 |

---

## 关联系统工程三部曲

`mini_rootfs` 是 Linux 系统隔离与高解析无损音频工程技术栈的底层基石：

| 仓库 | 所处层级 | 核心职责 |
| :--- | :--- | :--- |
| **[`mini_rootfs`](https://github.com/overkazaf/mini_rootfs)** *(当前仓库)* | **ELF 动态链接与极简 Rootfs 层** | 纯 C 仿 Bionic ELF64 动态链接器（`mini_dlopen`/`mini_dlsym`）、Linux/Android 极简 Rootfs 组装与二进制 TCP 协议底座 |
| **[`sidecar`](https://github.com/overkazaf/sidecar)** | **无 Root 命名空间沙箱守护层** | 35 KB 纯 C 非特权 `CLONE_NEWUSER \| CLONE_NEWPID` chroot 启动器，支持 PTY 行缓冲实时日志、50 ms `--wait-ports` 端口就绪探测与 `SIGUSR1` 进程内热重启 |
| **[`aria`](https://github.com/overkazaf/aria)** | **无损音频流式解密与 HTTP API 层** | Python Apple Music 无损音频 REST API 与 CLI 服务，支持 AAC 256k 与 Hi-Res ALAC（24-bit / 最高 192 kHz），通过全双工流水线 TCP RPC 驱动 `sidecar` 达到 15.3 MB/s 解密吞吐 |

### 进阶技术文档

- **[🌐 在线交互式技术文档与 ELF 加载可视化](https://overkazaf.github.io/mini_rootfs/)**
- **[`ROOTFS_IMPLEMENTATION_GUIDE.md`](./ROOTFS_IMPLEMENTATION_GUIDE.md)** — 从 QEMU、Unicorn、Unidbg 到自研原生 ELF 加载器与服务端 FairPlay DRM 流式解密的完整实现指南
- **[`docs/ELF_REFERENCE.md`](./docs/ELF_REFERENCE.md)** — ELF64 文件头、程序头、动态段标签与重定位结构字节级速查手册
- **[`docs/FAQ.md`](./docs/FAQ.md)** — 段页对齐、符号可见性与 Android Bionic 兼容性常见问题解答

---

## 开源许可

本项目采用 [MIT License](./LICENSE) 开源许可协议。
