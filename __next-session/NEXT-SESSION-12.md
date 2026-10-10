# 交接 12（2026-10-10 夜）—— ★re0hook 注入打通（DT_NEEDED + C 库 + 运行时守卫）

> 上一份 `NEXT-SESSION-11.md`（同目录，已封存）。三仓库：server `Re0_dedicated_server` / client `Re0_dedicated_client` /
> docs（本目录）。所有改动**已提交、未 push**。约定同前：客户端同包名打补丁；每轮新 `NEXT-SESSION-<N>`；
> **代码+changelog+TODO 同一笔提交**；提交信息用短 `Scope: 简述`。

## 0. 本轮成果（2026-10-10 夜）：注入机制**打通**，比原计划（DEX / ELF 手术）简单得多

1. **三个关键发现（推翻/修正旧结论）**
   - `libShellClient.so` **有可执行洞穴**：两 LOAD 之间的 `0x48C` 零填充（`0x530FCC..0x531458`，扩段 filesz 后 R+X）——
     方案C 的 `tools/native-binary/build_c2.py` 早就在用；"没有 code cave"的旧结论只对 `.text` 成立。
   - `files/modules/libShellClient.so` **只是缓存**：游戏**每次启动**都用 APK 里的 .so 覆盖它
     （root 把目录设成只读也挡不住）→ **改 .so 必须真正打进 APK**（`CONTRIBUTING.md` 说的就是这个）。
   - `.dynamic` 表（@`0x553F90`，声明 41 槽）实际 **[34] 之后全是 0** → **借空槽 [35] 写 `DT_NEEDED` 即可**，
     名字串放洞穴尾 + 放宽 `DT_STRSZ`（**不碰 `.got`、不动段表、不用 DEX**）。
   - 顺带修正：`native_Gamma/libShellClient.so`（md5 `2AC244…`）是**原版**；线上跑的是
     `native_Gamma/libShellClient.patchedC2.so`（md5 `07cc33c892cfcb06bfa9d84c5608f113`）。

2. **产出（`Re0_dedicated_client/re0hook/`）**
   - `tools/mk_patch.py`（keystone 汇编 + 结构 assert）：把 `patchedC2.so` →
     `libShellClient.patchedD.so`（md5 `a8757330ea9517d6f04717a32ea497c4`）：
     守卫 trampoline（86B，放 `0x531110`）+ `.dynamic[35] = DT_NEEDED "libre0hook.so"`（**相对名**，双包通用）+
     名字串 `0x531410` + `DT_STRSZ 0xEDDB3→0x4E4812`；同时生成 `re0_patch_blobs.h`。
   - `re0hook.c` + `build.bat`（NDK r30）：构造器 `dl_iterate_phdr` 找父库基址 → 校验 `0x33E55C` 原指令（`d1 f8 24 31`）
     → mprotect 写 trampoline → `0x33E55C` 改 `B.W 0x531110`
     = **`CManor::AddManorUnit` peer-kill 空 owner 守卫（治 `fault 0x124`）**；
     命中/空 owner 计数写父库扩展 bss `0x6D7000`(hits)/`0x6D7004`(null-skips)，另起线程每 3s 打 logcat（`-s re0hook`）。
   - `tools/test_tramp.py`：Unicorn 全链路仿真（SKIP/CONT/计数/SP 平衡）**PASS**。
   - `README.md`：完整机制/构建/部署/踩坑（含"`ldr r3,[r12]` 必须 32 位编码""无条件 `b` 是 11 位立即数"等）。

3. **封包/装机（MT MCP，实测流程）**
   - `mt_apk_workspace_open`（源 = `/storage/emulated/0/MT2/mcp/re0_apks/re0_1.3.3_face{,_bili}.apk`，最新包）
     → `mt_apk_session_create` → `mt_apk_copy_entry(direction=local_to_edit_session)` **替换**
     `lib/armeabi-v7a/libShellClient.so` + **新增** `lib/armeabi-v7a/libre0hook.so` → `mt_apk_session_check` →
     `mt_apk_build(sign=true)`。
   - 产物：`re0_1.3.3_hook.apk`（73707638B）/ `re0_1.3.3_hook_bili.apk`（78179658B），V1/V2/V3 同签名
     `a40da80a59d170caa950cf15c18c454d47a39b26989d8b640ecd745ba71bf5dc`（MT 的 key，**别丢**）。
   - 装机：`pm install -r` + **删 `files/modules/libShellClient.so`**（强制自新 APK 刷新）。
   - **实测证据**：`libre0hook.so` 加载于 `/data/app/.../lib/arm/` ✓；logcat `parent/loaded/guard installed` ✓；
     进程内存 `base+0x33E55C` = `f2 f1 d8 bd`（`B.W 0x531110`）✓；洞穴 trampoline 与产物**逐字节一致** ✓。

4. ⏳ **还没验完（下轮第一件事）**：
   - 进一局对局画几笔 → `adb logcat -s re0hook` 应出现 `hits=N null-skips=M`
     （= **Houdini 确实在执行运行时写入的代码**；若一直 0 → 说明有 AOT 翻译缓存之类，需改回"静态洞穴 hook"写法）。
   - 真人局 peer-kill / 圈全场 / 重连：`fault 0x124` 场景不再崩（服务端侧原子批修复仍在，此为双保险）。

## 1. 关键机制（本轮新增/修正，速查）
| 项 | 值 |
|---|---|
| 父库洞穴 | `0x530FCC..0x531458`（R+X，build_c2 扩 filesz=0x531458） |
| 洞穴空闲块 | `0x5310FE..0x5311CC`（206B，本次用 `0x531110`）、`0x531404..0x531458`（尾，名字串用 `0x531410`） |
| `.dynamic` | @`0x553F90`；[35] 空槽 → `DT_NEEDED`（tag 1, val=stroff）；[36..] 仍为 0 = 终止 `DT_NULL` |
| `DT_STRSZ` | `0xEDDB3 → 0x4E4812`（slot[11]） |
| `DT_NEEDED` 名解析 | **相对名** → bionic 用"加载者 namespace"（app 的 `/data/app/<pkg>/lib/arm`）解析 ✓ 实测通 |
| 守卫语义 | `0x33E55C` R0 = 上一次虚调用返回的 owner（可 NULL）；NULL → 跳 `0x33E57C`；非 NULL → 原路 `0x33E564` |
| 计数器 | 父库扩展 bss `0x6D7000/0x6D7004`（领地缓冲只用 `0x6C8000..0x6D2FD8`） |
| 打包 | MT MCP `http://127.0.0.1:8787/mcp`（JSON-RPC 可直接 fetch）；`copy_entry` 的 direction 只有 `workspace_to_local`/`local_to_edit_session` |
| 签名 | `a40da80a…`（MT key） |

## 2. 当前状态 / 未完（以两端 `TODO.md` 为准）
- ✅ 注入链路：库被加载 + 守卫写入内存（字节级验证）✓；双包已装机。
- ⏳ 待实测：`hits=` 计数（Houdini 执行性）/ peer-kill 不崩。
- ❌ 未解（沿用 11）：出局结算"领地分"口径（搁置）、击杀归属（搁置）、**轨迹线同步**（现在有 C 库这条正路了）。
- 服务端 TODO：托管跑 AI、结算页个人战绩、团战随机化/组队随机 + `--team-fixed`、`C2F #5`、死代码、KCP、`MatchMode`、World 社交/组队。

## 3. 运行 / 环境（本轮经验）
- **MuMu（emulator-5558）不是 AVD**（AVD 列表里没有它）→ 用户自己开着的；OpenCode/本会话重启不会杀 MuMu，但三服会被杀。
- 三服：version 18080 / world 15062 / field 15063（本轮 field=进程 17648 一直活着）；自测 `python -m server.selftest.smoke_field7`。
- MT MCP：MuMu 恢复后需 `adb forward tcp:8787 tcp:8787`；本次直接 fetch JSON-RPC 驱动成功（工具集很全：
  `mt_apk_*` 含 native 反汇编/补丁（keystone）、`mt_file_*`、`mt_zip_*`）。
- 日志：`adb logcat -s re0hook`；`/data/user/0/<pkg>/files/re0hook.log`（bili 包因硬编码路径写不出，看 logcat）。

## 4. 下次接手推荐顺序
1. **~~验证本轮补丁~~ 已验证 ✓**（实机 `hits=1`，见 §6 补记）：运行时补丁机制成立。剩余观察项（低风险）：
   真人局 peer-kill / 圈全场长跑不崩（服务端原子批 + 本守卫双保险）；`guard=REVERTED!` 若出现说明补丁被覆盖（查谁改的）。
   回滚手段（如需要）：装回 `re0_1.3.3_face{,_bili}.apk`。
2. **线同步 handler（C 版，用 re0hook 这条路）**：hook `CGameConnToField::RegisterMsgCmd@0x389844`（本库可运行时改派发表/追加 id）
   → `CManorClient::CreateManorLine@0x392B04` → `CManorLine::AddUnit` → `CPlayerClient::SetCurLine@0x394EDC`；
   服务端在重连/迟到时只给本人下发线格（客户端 TODO (b) 的设计）。
3. 服务端 TODO 继续（§2）。
4. 如用户恢复兴趣：出局结算"领地分"口径 / 击杀归属。

## 5. 本轮提交（新→旧）
- **client `5d09df3`**：re0hook DT_NEEDED 注入打通（patchedD + C 库守卫 + keystone/Unicorn 工具）；CHANGELOG/TODO 记录
  （含"`files/modules` 是缓存、必须封包"的重要修正）。
- **server `b256fac`**：TODO 记录注入打通 + 下一步（线同步 handler）。
- **docs `dda2525`**：本文件（`__next-session/NEXT-SESSION-12.md`；§5 哈希即本文提交）。

## 6. 补记（2026-10-10 夜后）—— 规则B 修正 + re0hook 双包通用 + 新约定

- **完胜规则B（全灭 zhuWin）门槛修正**（server 代码 `ab51431` / 记录 `d34f1c0`）：
  用户口径——该规则**仅"全场唯一真人"时有效**；**≥2 真人时作废**。原型就是官方速通"1 真人 + 3 人机"
  （两 AI 互撞死、玩家补掉最后一个 AI）。此前（`9f42e5c`）≥2 真人时"其他人只是死亡（重生 CD、几秒后复活）"
  会被误判为完胜 → 实测：**屠场者收到结算、其余被杀真人收不到、还留在局里继续打**。
  修：LIMIT 分支规则B 加 `_real_n == 1`（已入场未结算真人会话数）；规则A（出局完胜）不受影响。
  自测加 **case42** 回归（1真人→胜 / 2真人→作废）→ **42 例全过**。**待复测：≥2 真人互杀到底的场景**。
- **re0hook 标记文件路径双包通用**（client 代码 `fa9bf16` / 记录 `fef8421`）：`MARKER_PATH` 从写死 `com.shandagames.bop`
  改为读 `/proc/self/cmdline` 首段拼 `/data/user/0/<包名>/files/re0hook.log`（拿不到则只打 logcat）。
  重编 `libre0hook.so`（md5 `190ba220f0c3b4c3f69d88723500d389`）→ 重打 `re0_1.3.3_hook{,_bili}.apk`（同签名）→
  两包装机 + 起 bop 实测：库加载 ✓ / `loaded`/`guard installed` ✓ / 标记文件正常 ✓。
- **re0hook 心跳日志**（client 代码 `ef82ad7` / 记录 `cf9fc34`）：用户反馈"`logcat -s re0hook` 只有启动三行、
  看不到每 3 秒计数" —— 原实现是"**计数变化才打**"，没进对局/计数为 0 时一直静默。改：watcher 变**真·每 3 秒无条件**
  打 `hb #n hits=N null-skips=M guard=ok|REVERTED!`（心跳=线程活着；`guard`=补丁是否仍在原位），线程名 `re0hook-hb`；
  顺带修注释里 `*/` 提前闭合的编译坑。重编 `libre0hook.so`（md5 `758f8ae5bae4253fc861375d3930ad47`）→ 重打两包装机
  实测 `hb #0..#5 ... guard=ok` ✓。**→ 仍欠：进对局让 `hits` 增长（Houdini 执行运行时补丁的最终证据）。**
- **★★运行时补丁实机验证通过**（client 代码 `c4578df`）：用户游玩中 logcat 打出 **`hits=1 null-skips=0 guard=ok`**
  —— **Houdini 确实执行了运行时写入父库洞穴的 trampoline**（守卫命中、按原路径返回、游戏无异常）。
  ⇒ "DT_NEEDED + C 库 + 构造器运行时改写"这条机制**成立**（上面那条"仍欠"已清），**不必**退回静态穴 hook；
  **线同步 handler 可直接用本库 C 环境开发**。同时按用户口径把日志改回**只在变化时输出**（3s 检查线程保留、默认静默；
  `hb` 无条件心跳只用于一次性确认线程活着、已完成使命）；重编 `libre0hook.so`
  （md5 `87993e0e9735f40acb3c939e7b4ac31a`）→ 重打两包装机（启动三行后静默 ✓）。
- **约定更新（`CONTRIBUTING.md`，用户维护）**：① **changelog/todo 与代码分开提交**（"不可能预知提交哈希"）；
  ② **不要用 `files/modules/` 热换**（只是缓存，启动即被 APK 覆盖）；③ APK 包体位置 / MT MCP 8787 / MuMu 环境
  按规定路径（见该文档）。本补记起遵守。
