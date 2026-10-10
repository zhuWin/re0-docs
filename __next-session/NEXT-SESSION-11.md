# 交接 11（2026-10-10）—— 限时赛/FFA 三·四测：崩溃族收口 + 完胜/出局/结算一揽子 + Native 工具链调研

> 上一份 `NEXT-SESSION-10.md`（草稿，同目录）。服务端仓库 `Re0_dedicated_server` / 客户端 `Re0_dedicated_client` /
> 文档 `docs`。所有改动已提交、**未 push**。约定同前：客户端同包名打补丁；每轮新 `NEXT-SESSION-<N>`；
> **代码+changelog+TODO 同一笔提交**；妥协代码 `HACKHACK yyMMddHHmm <提交者>`；提交信息用短 `Scope: 简述`。

## 0. 本轮主线（2026-10-10 三·四测）

1. **`fault 0x124` 崩溃族定位 + 收口**：t23/t25(重连)、t28/t29(圈全场)、t30 —— 同签名（`esi=3`）。
   IDA 定位 = `CManor::AddManorUnit`（`0x33E424`）**peer-kill 分支**：取"对方单元所属旗的 owner 玩家"（vtable[1]）后
   **无 null 检查**读 `[owner+0x124]`（`0x33E55C/E560`）→ owner=NULL 即崩。
   **根因窗口**：`#17`(建旗) 与 `#2`(绑玩家) 若落在**不同 KCP 批**，客户端两批之间跑一帧"本地圈地" → 踩到**尚无 owner 的旗**。
   **修**：新增 `_send_manor_player(#17, #2, skip)` 把两者放进**同一个 `send_field_many` 批**；用于
   **真人重生 / AI 渐增(`_limit_ai_ramp`) / AI 重生 / 入局 join**。用户复测：圈全场/重连不再崩 ✓。
2. **AI 顶替掉线真人 → 必须新建旗**（`75cb9bc`）：修 t27 `fault 0xc`（沿用旧 manor id → AI 绑到已释放旗 → 铁头击杀时
   `RemoveLinesByPlayer` 读 `[manor+0x2C]==0` → 崩）。`_limit_ai_ramp` 一律 `alloc_manor_id()` 新建。
3. **断线"托管"（去 AI 顶替，全局）**（`b31cacc`/`e852f31`）：会话 30s 回收时**保留坑位与角色**（不销毁、不 AI 顶替），
   团战同样适用；重连**沿用断线前位置** + **继承旧轨迹**。
4. **"对局无法结束 / 倒计时 0 秒反复循环"**（`a30feda`）：根因 = 托管把掉线真人留在 `MATCH.reals`（`finished` 仍 False）
   → `new_match` 判"旧局续" → `join_ms` 陈旧。修：`_maybe_close_match()` + `new_match` 加"限时局时间已到当新局"。
5. **关局判定修正**（`6c1b946`）：审查发现 `_maybe_close_match()` 把"出局后断开、`_finish_commit` 未跑成"的会话当**活跃**
   → 本局**永不关闭** → 下一局判"旧局续" → **不触发 `territory_reset`** → **复用未清场 Field**（旧领地/计分/AI 残留）。
   修：活跃判定**排除"坑位在 `teams_out`"的会话**。用户复测：**第 2 局不再残留旧领地 ✓**。
6. **完胜 / 出局一揽子**：
   - **AI 无空地重生 → 直接出局**（不再 `+15s` 重试，修"`/suicide` 后 AI 又回来"）+ `#16` 横幅；
   - **仅剩一队 → 幸存真人"完胜"**（`_finish_match(2)`，type2 → 强制 rank1）。**修**：真人"无空地→出局"分支
     (`respawn()`) **漏调 `eval_teams_out()`** → 多真人时幸存者不结算（`9f42e5c`）。
   - **zhuWin 补充规则（规则B）**：限时赛中**除一人外全部死亡**（同在重生 CD）→ 判唯一存活玩家胜利（官方速通例）。
   - **限时赛出局 → 排行榜 `#14` 除名**（`3c63c68`，含 nRoomType 7/9；团战保留归 0）。
7. **死亡不再清零经验**（`450de5b`）：死亡按 `DEATH_EXP_KEEP=70`（保留 70%）扣经验 + `exp_to_level` 降级；
   `respawn()` 重发 `#23 prop6/7`。用户确认 ✓。
8. **结算页 AI 名称 → 本局结束时的快照**（`b8884b4`）：`_finish_match()` 冻结 `_settle_ai/_settle_aiseq`，
   `_finish_commit` 经 `_ainame()` 取名（修"AI_4_11 仅一方可见 / AI6/AI7-10 回退名"）。
9. **出局拒绝重进**（`f2cb662`）：入局准入——坑位在 `MATCH.teams_out` 的账号 → `F2C #10 NotifyFieldKick` 拒绝；
   `_maybe_close_match()` 关局时清 `teams_out`（否则新局首个入场被误挡）。**出局时清其领地**（`d57f31f`）。
10. **迟到者线/旗色**（`6cb987a`）：给**他人**的广播改为**先 `#17` 后 `#2`**（`#2` 建玩家需按 ctx `SPC_TEAM_ID` 绑 `+292`；
    旗不存在 → `+292=null` → `CPlayer::OnSetPosition` 跳过"线"逻辑 → 对端看不到其轨迹线）。**用户确认 ✓**。
11. **Native 工具链调研** → `docs/native-toolchain.md`（NDK r30 已装；3 条构建路线）。
12. **re0hook 注入库落地**（`Re0_dedicated_client/re0hook/`）：构造函数→找基址→**就近 mmap RWX** 放 trampoline→
    改目标指令为 `B.W tramp`；首个补丁 = `CManor::AddManorUnit` 空 owner 守卫（治 `fault 0x124`）。NDK r30 编译通过
    （`ELF32/EM_ARM`）。**未注入**（`DT_NEEDED` 无空间，见 §5）。

## 1. 关键机制（新增 / 再确认）
- **`#17` 建旗 + `#2` 绑玩家**：`#2` 用 ctx `SPC_TEAM_ID` 去 `GetManor(id)` 绑玩家 `+292`；**旗必须先存在**（否则不画线）。
  **两者必须同批**（否则中间插帧 → peer-kill 读无 owner 旗 → fault 0x124）。
- **`CManor::AddManorUnit`（`0x33E424`）peer-kill**：`0x33E55C/E560` `LDR.W [R1/R0,#0x124]`（+292=玩家绑的旗）。
- **`CManor::RemovePlayer`（`0x33E90E`）**：空旗尾调 `vtable[6]` 删除；复用 id → `RemoveLinesByPlayer` 读 `[manor+0x2C]==0` → fault 0xc。
- **`eval_teams_out()` LIMIT 分支**：规则A（除一队外全**出局**）+ 规则B（除一人外全**死亡**，同在重生 CD）→ 幸存真人 `_finish_match(2)`。
- **`type2 = eSettlementType_OthersDie`** → 结算强制 rank1（完胜）。
- **`_maybe_close_match()`**：无"已加入且未结算**且未出局**"的在场会话 → 关局（清 `reals/trusteeship/teams_out/started`）。
- **客户端 .so 无可执行 code cave**（`.text` 唯一 15B 零区是字面池）；→ 注入走 **`DT_NEEDED` 引独立 `libre0hook.so`**
  （构造函数里运行时打补丁）。见 `docs/native-toolchain.md` 与客户端 `TODO.md`。

## 2. 当前状态 / 未完（以两端 `TODO.md` 为准）
- ✅ **用户已确认**：迟到者线/旗色；`fault 0x124`(圈全场/重连)；对局不再循环；新局不残留旧领地；
  多真人屠场**完胜**；排行榜除名；出局**拒绝重进**；死亡**不清零经验**。
- ⏳/❌ 仍未解：
  - **出局角色结算仍显示"领地分"**（应只保留击杀/连击等）——用户暂忘官方口径，**先搁置**。
  - **击杀归属偶发错**（"领地杀"时更近者抢归属；服务端无"最近玩家"规则 → 疑在客户端）——**用户要求搁置**。
  - **轨迹线同步**（重连/迟到看"在画的线"）——需 **libre0hook 注入**。
  - 名牌"连接中/托管中"；托管**跑 AI 逻辑**（现=停留不动）；结算页**个人战绩**（被击杀列表/皮肤）；
    团战初始领地**随机化**；团战缺省队伍分配改**完全随机** + `--team-fixed`；World **社交**/**组队**；`C2F #5 ExitRoom`；死代码；KCP；`MatchMode`。

## 3. 运行 / 部署（本轮经验）
- 三服：version(HTTP **18080**)/world(TCP **15062**)/field(UDP **15063**)；启动见 `docs/server-startup.md`
  （World 需 `RE0_TEAM_SPLIT=1`；Field `--team-split`）。自测：`python -m server.selftest.smoke_field7`（41 例）。
- **用户电脑蓝屏 / OpenCode 重启会杀掉三服**（shell 被 cancel，进程可能残留）→ 重启前先
  `Get-CimInstance Win32_Process` 清掉旧 field/world/version（否则端口占用 bind 失败），再按序拉起；
  `adb root` 会重置 `adb forward tcp:8787`（MT MCP）→ 需重加。
- Field 的 stdout 建议重定向到文件（`*> %TEMP%\re0_field_bg.log`），避免后台 shell 结束时的巨量输出刷屏。
- tombstone：`adb root` → `adb pull /data/tombstones/tombstone_N` → `_crash/parse_tb.py`（含栈候选）。
  本轮留档 `tombstone_16..30`。
- 客户端日志（排查神器）：`/storage/emulated/0/Android/data/<pkg>/files/log/YYYYMM/CGameAppClient_*.log` 与 `..._Err_*.log`
  （pkg = `com.shandagames.bop` / `…bop.bilibili`）。

## 4. 本轮提交（server，新→旧，节选）
`d57f31f` 出局清地 ｜ `9f42e5c` 多真人完胜不结算修复 + zhuWin 规则B ｜ `6c1b946` 关局判定排除出局会话 ｜
`f2cb662` 出局拒绝重进(`#10`) ｜ `b8884b4` 结算页 AI 名快照 ｜ `3c63c68` 限时出局排行榜除名 ｜
`76a9f9a` 完胜/AI 无空地出局 ｜ `450de5b` 死亡不清零经验 ｜ `0920594` 入局 `#17`+`#2` 原子 ｜
`7460193` 重生/AI 空批 ｜ `00dc791` 模式不过期 + 回退 A1' ｜ `a30feda` 对局循环修复 ｜
`6cb987a` `#17` 先于 `#2`（线/旗色）｜ `b60d5b4`/`54b8362` A1(A1' 回退) ｜ `e852f31`/`b31cacc` 托管(全局) ｜
`75cb9bc` t27 修复。
**docs**：`docs/native-toolchain.md`（新）+ `NEXT-SESSION-11.md`（本文）。**client**：仅 TODO 记录（未改包）。

## 5. 下次接手推荐顺序
1. **re0hook 注入（本轮已到"编译通过、未注入"）**：工具链就绪（NDK r30，见 `docs/native-toolchain.md`）；
   工程 `Re0_dedicated_client/re0hook/`；产物 `libre0hook.so`（`ELF32/EM_ARM/ET_DYN` = armeabi-v7a）✓。
   **阻塞**：`libShellClient.so` 的 `.dynstr` 尾仅 **1B**、`.dynamic` 尾仅 **4B** → **无法追加 `DT_NEEDED`**；
   且 9 个既有依赖（`libEGL/libGLESv2/libdl/liblog/libandroid/libOpenSLES/libstdc++/libm/libc`）**全在用**
   （`libandroid` 的 `AInputQueue*/ANativeWindow*/AConfiguration*` 等都被 import）→ **也不能"改名顶替"**。
   **下一步择一**：
   - **① 改 DEX（推荐先试）**：在 app 早期类（如 `Application`/启动 Activity）的静态初始化里加
     `System.loadLibrary("re0hook")`；库内**起线程轮询**等 `libShellClient` 出现（`dl_iterate_phdr`/`/proc/self/maps`）再打补丁。
     **免 ELF 手术**、可行度高。
   - **② ELF 手术**：扩 `.dynamic` 所在 LOAD / 把 `libre0hook.so` 名写进 `.dynstr`（并改 `DT_STRSZ`）→ 追加 `DT_NEEDED`。
2. **用 re0hook 解决"线同步 / 归属"**：注入新消息 handler（`CGameConnToField::RegisterMsgCmd@0x389844`）或
   运行时守卫（`CManor::AddManorUnit` 的 `0x33E560` 前加 `R0==0` 跳过 —— `re0hook` 首个补丁已写好）。
3. **服务端 TODO 继续**（不需客户端）：托管**跑 AI**；结算页**个人战绩**；团战领地**随机化** / 队伍分配随机 + `--team-fixed`；
   `C2F #5 ExitRoom`；死代码；KCP；`MatchMode`；World 社交/组队。
4. **复盘未解项**：出局结算"领地分"口径、击杀归属（若用户恢复兴趣）。
