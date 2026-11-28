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
> 真实 SDK 根 = **`D:\Android\Sdk`**（下述组件均在此下）。

| 项 | 现状 |
|---|---|
| Android NDK | **✓ 有**：`D:\Android\Sdk\ndk\30.0.16248370`（**r30**，内置 **clang 21.0.0**，`source.properties` → `Pkg.ReleaseName = r30`） |
| CMake | **✓ 有**：`D:\Android\Sdk\cmake\4.1.2`（`cmake 4.1.2`） |
| cmdline-tools | **✓ 有**：`D:\Android\Sdk\cmdline-tools\latest\bin\{sdkmanager,avdmanager,apkanalyzer,d8,...}.bat`。⚠ `sdkmanager` 启动会打印**弃用告警**，官方改用 `android sdk`（`cmdline-tools\latest\bin\android.exe`） |
| NDK 自带 binutils | `...\toolchains\llvm\prebuilt\windows-x86_64\bin\{llvm-readelf,llvm-objdump,llvm-nm}.exe`（**无需**再依赖 MSYS2） |
| NDK clang 包装脚本 | `...\bin\armv7a-linux-androideabi{21..37}-clang.cmd`（覆盖 API **21–37**） |
| MSYS2 | **有**：`C:\msys64\ucrt64\bin\{gcc,g++,as,ld,ar,objdump,readelf,cmake}`；`C:\msys64\usr\bin\pacman.exe` 可用（网络可达 `repo.msys2.org`）。MSYS2 的 `clang64`/`clangarm64` 仍为空 → **已不需要**（NDK 自带 clang） |
| `ANDROID_HOME`（⚠ 不一致） | 仍指向 `C:\Users\Mizukoud\scoop\apps\android-cli\current\Sdk`（**空壳**，无 `ndk`/`cmake`）。**与真实 SDK 不符**，建议改为 `D:\Android\Sdk`（`ANDROID_SDK_ROOT` 未设） |
| Java | `C:\Program Files\Zulu\zulu-24`（`JAVA_HOME`） |
| 其它 | VS2022 / VS18；conda Python `D:\ai\svc-fusion\project\.conda\python.exe` |
| 设备 | `emulator-5558`（`adb devices` → `device`） |

### 1.1 工具链自检（2026-10-10 实测 ✓）
用 NDK r30 的 API21 包装脚本编译一个小 `.so`，端到端通过：
```bat
toolchains\llvm\prebuilt\windows-x86_64\bin\armv7a-linux-androideabi21-clang.cmd ^
    -shared -fPIC -O2 -o t.so t.c
```
`llvm-readelf -h t.so` 结果：`Class=ELF32`、`Data=2's complement, little endian`、`Type=DYN`、`Machine=ARM`
→ 与 §0 目标 ABI（**armeabi-v7a**）**完全一致** ✓。产物含 `DT_NEEDED libc.so`（bionic 桩）。

## 2. 构建路线
### 优先 —— Android NDK　【**环境已就绪 ✓**（见 §1）】
1. NDK **r30（30.0.16248370）** 与 **CMake 4.1.2** 已装，**无需**再补 `cmdline-tools`。
2. 直接编译（NDK 自带包装脚本，不必配 PATH）：
   ```bat
   set NDK=D:\Android\Sdk\ndk\30.0.16248370
   "%NDK%\toolchains\llvm\prebuilt\windows-x86_64\bin\armv7a-linux-androideabi21-clang.cmd" ^
       -shared -fPIC -O2 -o libre0hook.so hook.c
   ```
   （或 `clang --target=armv7a-linux-androideabi21 ...`；有完整 bionic 头与 `libc.so` 桩，可用 `mprotect` 等。）
3. 目标为 Android 7.1 (API25) （亦可 `-31-clang`，覆盖 21–37，当前测试环境 Android 12）。
4. 需要补装/换版本：`sdkmanager "ndk;30.0.16248370" "cmake;4.1.2"`（新 CLI：`android sdk install ndk`）。
   ⚠ 因 `ANDROID_HOME` 可能指向空壳 SDK，直接跑 `sdkmanager` 前建议先把它改到 `D:\Android\Sdk`，或显式 `--sdk_root=D:\Android\Sdk`。
   刚刚更改了环境变量，但可能当前环境仍在用旧变量

### 备份方案（轻量：无 libc，raw syscall）—— MSYS2 **clang + lld + `-nostdlib`**（*现已不需要，仅备选*）
- `pacman -S mingw-w64-clang-x86_64-clang mingw-w64-clang-x86_64-lld`（装到 `C:\msys64\clang64`）。
- 我们的构造函数只用 **raw syscall**（`svc #0`）做 `mprotect`/`mmap` → **不需要 bionic 头/库**：
  ```sh
  clang --target=armv7a-linux-androideabi21 -nostdlib -fuse-ld=lld -shared -fPIC -o libre0hook.so hook.c
  ```
  （产物无 `DT_NEEDED`；用 `.init_array` 注册构造函数。注意 `-nostdlib` 下勿用 libc 符号。）


## 3. 产物要求 / 校验 / 放置
- `.so` 必须 **32-bit / LSB / EM_ARM**；用 **`.init_array`** 注册构造函数（加载即执行）。
- 校验：优先用 NDK 自带 binutils
  `D:\Android\Sdk\ndk\30.0.16248370\toolchains\llvm\prebuilt\windows-x86_64\bin\llvm-readelf.exe -h libre0hook.so`（看 Class/Machine）、
  `llvm-objdump.exe -d`（看 `svc` 序列与 `.init_array`）；亦可沿用 MSYS2 `C:\msys64\ucrt64\bin\readelf.exe`。
- 放置：打进 APK 的 `lib/armeabi-v7a/libre0hook.so` → 装机后落到 app 的 native 库目录（bionic 对裸名 `DT_NEEDED` 可搜到）。
- 注入：给 `libShellClient.so` 的 `.dynamic` 追加一条 **`DT_NEEDED libre0hook.so`**（名字写进 code cave，
  同时放宽 `DT_STRSZ` 与 `.dynstr` 节头 `sh_size` —— Android 12+ bionic 以后者为准，只改前者会在
  `linker_phdr.cpp:193 get_string` 处 abort）。

## 4. 注入要点（回顾，见客户端 TODO §"没有可用 code cave"）
- 追加 `DT_NEEDED` **必须保留 `DT_NULL` 终止**、条目数够，否则**加载器直接拒载**（游戏起不来）。
- **Android 12+ bionic 的 strtab 口径**：`.dynamic` 节头 `sh_link` → `.dynstr` 节头 `sh_size`。
  只放宽 `DT_STRSZ` 不够；新字符串索引必须同时 `< .dynstr.sh_size`，否则
  `linker_phdr.cpp:193 get_string CHECK 'index < strtab_size_' failed` → SIGABRT。
  用 `re0hook/tools/verify_so.py` 静态校验（同时检查旧 `DT_STRSZ` 口径）。
- 构造函数**先于**被依赖库自身的初始化执行（对我们"运行前打补丁"是优点）。
- 补丁手段：`mprotect(页, RWX)` 后写字节（守卫 / 装消息 handler / 挂钩子），再恢复页保护。
- ⚠️ 这是"**以后**解决**归属/轨迹线同步**等问题"的路线；在此之前**服务端能做的先做**。
