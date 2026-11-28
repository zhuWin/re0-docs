# Android 12+ bionic 的 DT_NEEDED 注入陷阱（`.dynstr` 节头）

> 2026-11-28。现象：修补后的客户端在 Android 13 ARM64 实机上启动约 2 秒即 SIGABRT，
> MuMu（Android 12 / Houdini）却一切正常。

## 1. 现象

```
Abort message: 'bionic/linker/linker_phdr.cpp:193: get_string CHECK 'index < strtab_size_' failed'
signal 6 (SIGABRT), code -1 (SI_QUEUE)
#00 pc 000a7dc2  /apex/com.android.runtime/bin/linker (__dl_abort+138)
```

崩溃发生在**加载 `libShellClient.so` 时**，此时我们的代码一行都还没执行。

## 2. 根因

我们的注入方式（`re0hook/tools/mk_patch.py`）是给父库 `.dynamic` 借一个空槽写入：

```
DT_NEEDED  "libre0hook.so"
```

名字串放在父库尾部的 code cave `0x531410`，对应字符串表索引 `0x4E47E4`。
旧实现只把 `DT_STRSZ` 从 `0xEDDB3` 放宽到 `0x4E4812`（覆盖索引），并想当然地认为
"bionic 按 `PT_DYNAMIC` 解析，不按节"。

**这在 Android 12+ 已经不成立。** bionic 的 `ElfReader::ReadDynamicSection`
（`linker_phdr.cpp`，Android 12/13/14 相同）实际做的是：

```cpp
// 1. 从节头找 SHT_DYNAMIC
// 2. dynamic_shdr->sh_link -> 被链接的 .dynstr 节头
const ElfW(Shdr)* strtab_shdr = &shdr_table_[dynamic_shdr->sh_link];
// 3. 直接按 .dynstr 节头的 sh_offset/sh_size mmap
strtab_fragment_.Map(fd_, file_offset_, strtab_shdr->sh_offset, strtab_shdr->sh_size);
strtab_ = static_cast<const char*>(strtab_fragment_.data());
strtab_size_ = strtab_fragment_.size();          // ★ 不是 DT_STRSZ
```

`get_string()`：

```cpp
const char* ElfReader::get_string(ElfW(Word) index) const {
  CHECK(strtab_ != nullptr);
  CHECK(index < strtab_size_);    // ★ Android 13 linker_phdr.cpp:193
  return strtab_ + index;
}
```

所以实际约束是：

```
DT_NEEDED 的字符串索引  <  .dynstr 节头的 sh_size
```

旧包：`0x4E47E4 < 0xEDDB3` 不成立 ⇒ `CHECK` 失败 ⇒ SIGABRT。

## 3. 为什么模拟器没暴露

MuMu 是 x86_64 Android 12，armeabi-v7a 应用走 **Houdini** 翻译层，加载路径与真机
bionic 不同（旧包在 MuMu 上能正常加载）。因此这一类 ELF 结构问题**必须在真机/原生
bionic 上验证**，或者用静态检查代替。

## 4. 修复

`mk_patch.py` 在放宽 `DT_STRSZ` 的同时，定位 `.dynamic` 节头 `sh_link` 指向的
`.dynstr` 节头，把它的 `sh_size` 也改成同一个 `0x4E4812`：

```python
dynstr_sh = find_dynstr_shdr(d)          # 校验 sh_type=SHT_STRTAB / sh_offset
assert old_shsize == old_strsz
struct.pack_into("<I", d, dynstr_sh + 20, new_strsz)   # Elf32_Shdr.sh_size
```

- 名字串仍在 code cave `0x531410`，索引 `0x4E47E4 < 0x4E4812` ✓；
- 放宽后的 `.dynstr` 范围 `0x4CC2C..0x53143E` 在文件内（`0x55B050`），
  bionic 只是按文件区间 mmap，不检查节重叠；
- 旧 bionic 走 `DT_STRSZ`，新 bionic 走 `.dynstr.sh_size`，两者保持一致。

产物 `libShellClient.patchedD.so` 新 md5：`86e1cb9a16953d61c3be7fb404b57f5d`
（仅含本修复的构建；之后同一 `patchedD` 又加了 `IsDebug`→1，当前 md5 为
`70403f9509e56310a58ba70f20a1513d`，loader 相关字节不变）。

## 5. 静态验证

新增 `re0hook/tools/verify_so.py`，按**两种口径**检查：

- Android 12+：所有 `DT_NEEDED` / `DT_SONAME` / `DT_RPATH` / `DT_RUNPATH` 索引
  `< .dynstr.sh_size`，且字符串在表内有 NUL；
- 旧 bionic：同样的索引 `< DT_STRSZ`；
- `.dynamic` 节头与 `PT_DYNAMIC` 的 offset/size 一致；
- 文件范围合法。

对旧包（line24）会明确报：

```
[FAIL] 字符串索引 0x4e47e4 >= .dynstr.sh_size 0xeddb3（Android12+ bionic get_string CHECK 会 abort）
```

对新包与 `libre0hook.so`：`RESULT: PASS`。

## 6. 本轮产物与验证

- `re0_1.3.3_hook_line24_a13.apk`（bop）/ `..._bili_a13.apk`（bili）
  —— 基于原 line24 双包，替换为新的 `patchedD`；
- 签名仍为 AOSP testkey（SHA-256 `a40da80a…`），可直接覆盖安装；
- MuMu（Android 12）双包均安装并启动成功：
  ```
  re0hook: loaded pid=… parent=…
  re0hook: guard installed / factory hook installed
  re0hook: handler installed: slot=24 / slot=13
  ```
- **真实 Android 13 设备上的最终确认仍待用户安装新包**。
