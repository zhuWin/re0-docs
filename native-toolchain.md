# Native 工具链（armeabi-v7a / Android bionic .so）

> 目的：为**将来**编译我们自己的 `libre0hook.so`（armeabi-v7a、Android bionic）做准备 ——
> 用于"注入独立运行库 → 在其构造函数里**运行时打补丁**"，绕开"`libShellClient.so` 没有可执行 code cave"。
> 本文件只记录**环境事实**与**可复现的构建路线**；**尚未产出 .so**。

## 0. 目标 ABI（实测）
- `native_Gamma/libShellClient.so` ELF 头：`7f 45 4c 46`, **class=1(32-bit)**, **data=1(LE)**, **e_machine=0x28 (EM_ARM)**
  → 目标 = **armeabi-v7a**。
- 设备（`emulator-5558`，Android 12，System 镜像 x86_64）：
  `ro.product.cpu.abilist = x86_64,arm64-v8a,x86,armeabi-v7a,armeabi`
  → 走 **Houdini**（ARM→x86 翻译）执行 → 我们的 armeabi-v7a `.so` **能跑** ✓。

## 1. 本机现有环境（2026-10-10 实测）
| 项 | 现状 |
|---|---|
| Android NDK | **无**。`$env:ANDROID_HOME` = `C:\Users\Mizukoud\scoop\apps\android-cli\current\Sdk`（**空**）；`D:\Android\Sdk` 有 `build-tools/emulator/platforms/system-images/sources/...`，但**无 `ndk`/`cmake`** |
| clang / lld / llvm | **无**。MSYS2 的 `clang64`/`clangarm64` 目录存在但**空**；`pacman -Q` 无 clang/llvm/lld |
| zig | **无** |
| MSYS2 | **有**：`C:\msys64\ucrt64\bin\{gcc,g++,as,ld,ar,objdump,readelf,cmake}`；`C:\msys64\usr\bin\pacman.exe` 可用（网络可达 `repo.msys2.org`，HTTP 200） |
| Java | `C:\Program Files\Zulu\zulu-24`（`JAVA_HOME`） |
| 其它 | VS2022 / VS18；conda Python `D:\ai\svc-fusion\project\.conda\python.exe` |
| Android 工具 | **无 `sdkmanager`**（`cmdline-tools` 缺失）；scoop 的 `android-cli` 提供 `android` / `android-cli` 命令 |

## 2. 构建路线（择一）
### B（推荐：最省事/最正确）—— 装 **Android NDK**
1. 先补 `cmdline-tools`：下载 `commandlinetools-win-*.zip`（Google）解到 `D:\Android\Sdk\cmdline-tools\latest`；
   或直接用 scoop 的 `android` 命令。
2. `sdkmanager "ndk;26.1.10909125" "cmake;3.22.1"`（版本可换；NDK r23+ 均为 clang）。
3. 编译（NDK 自带包装脚本）：`%NDK%\toolchains\llvm\prebuilt\windows-x86_64\bin\armv7a-linux-androideabi21-clang.cmd`
   ```bat
   armv7a-linux-androideabi21-clang -shared -fPIC -O2 -o libre0hook.so hook.c
   ```
   （或 `clang --target=armv7a-linux-androideabi21 ...`；有完整 bionic 头与 `libc.so` 桩，可用 `mprotect` 等。）

### A（轻量：无 libc，raw syscall）—— MSYS2 **clang + lld + `-nostdlib`**
- `pacman -S mingw-w64-clang-x86_64-clang mingw-w64-clang-x86_64-lld`（装到 `C:\msys64\clang64`）。
- 我们的构造函数只用 **raw syscall**（`svc #0`）做 `mprotect`/`mmap` → **不需要 bionic 头/库**：
  ```sh
  clang --target=armv7a-linux-androideabi21 -nostdlib -fuse-ld=lld -shared -fPIC -o libre0hook.so hook.c
  ```
  （产物无 `DT_NEEDED`；用 `.init_array` 注册构造函数。注意 `-nostdlib` 下勿用 libc 符号。）

### C（兜底）—— 手搓极简 ELF
- 不依赖工具链：手工写 ELF 头 / `.dynsym` / `.dynstr` / `.dynamic` / `.init_array` / `.text`（一条 `svc` 打补丁的 ARM 机器码）。
  工作量较大但完全可控。

## 3. 产物要求 / 校验 / 放置
- `.so` 必须 **32-bit / LSB / EM_ARM**；用 **`.init_array`** 注册构造函数（加载即执行）。
- 校验：`C:\msys64\ucrt64\bin\readelf.exe -h libre0hook.so`（Class/Machine）、`objdump.exe -d`（看 `svc` 序列与 `.init_array`）。
- 放置：打进 APK 的 `lib/armeabi-v7a/libre0hook.so` → 装机后落到 app 的 native 库目录（bionic 对裸名 `DT_NEEDED` 可搜到）。
- 注入：给 `libShellClient.so` 的 `.dynamic` 追加一条 **`DT_NEEDED libre0hook.so`**（名字写进 `.dynstr` 尾部 padding）。

## 4. 注入要点（回顾，见客户端 TODO §"没有可用 code cave"）
- 追加 `DT_NEEDED` **必须保留 `DT_NULL` 终止**、条目数够，否则**加载器直接拒载**（游戏起不来）。
- 构造函数**先于**被依赖库自身的初始化执行（对我们"运行前打补丁"是优点）。
- 补丁手段：`mprotect(页, RWX)` 后写字节（守卫 / 装消息 handler / 挂钩子），再恢复页保护。
- ⚠️ 这是"**以后**解决**归属/轨迹线同步**等问题"的路线；在此之前**服务端能做的先做**。
