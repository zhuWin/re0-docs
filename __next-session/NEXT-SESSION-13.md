# 交接 13（2026-10-11 定稿）—— 三·四测后大批修复（完胜规则B门槛 / `#1` 颜色·幽灵旗 / 团战平分 / 开局误击杀 / 重启默认限时）；下一轮 = re0hook 做轨迹线同步

> 上一份 `NEXT-SESSION-12.md`（同目录，已封存）。三仓库：`Re0_dedicated_server` / `Re0_dedicated_client` / `docs`（本目录）。
> 约定见 `CONTRIBUTING.md`：**代码与文档分开提交**、每次改动注明提交哈希、**不用 `files/modules/` 热换**、
> APK 放 `re0_apks/`；MCP：Everything search / MT（需 adb forward 8787）/ **IDA**（本机 IDB = `native_Gamma/libShellClient.so.i64`）。
> 提交作者 `re0-dev <me@mizukoud.icu>`，用户 `zhuWin`。本轮改动**已提交、未 push**；自测 `python -m server.selftest.smoke_field7` → **45 例全过**。

---

## 0. 本轮（2026-10-11）成果 —— 用户已复测确认的项

| # | 修复 | 提交 | 说明 |
|---|---|---|---|
| 1 | **完胜规则B（全灭 zhuWin）门槛** | `ab51431` | 仅"**全场唯一真人**"时生效；≥2 真人**作废**（避免"别人只是死亡在重生 CD"被误判完胜）。自测 case42。 |
| 2 | **团战"领地分被真人独吞"** | `ddcc7e5` | 新增 `team_cell_owner()`：团队战按**棋盘格**在 `TEAM_MEMBER_OIDS[team]` 两人间平分（限时赛恒 = oid）；用于 `create_initial_territory` 与 `C2F #12`。自测 case10（语义改为**确定性归属**）。 |
| 3 | **开局 AI 误死 + 击杀误归另一队真人** | `2c74e55` | 日志实证是**客户端**开局 +0.3s 误上报 `@ENEMYOUT`、服务端照单计分 ⇒ ① `@ENEMYOUT` **入局 1s 静默窗**；② 开局 AI 出生点用 `_safe_spawn_cell()` 避开敌方（含真人）领地/位置。 |
| 4 | **入局/重连颜色错误（全变"错误的红色"）** | `f258bf3` | `#1` 条目第 5 字节是 **`color`**（IDA 证实），曾被误当 `hasLine` 填 0 → 全变 palette[0]；现按 `_manor_color(idx)`（`TEAM_COLORS[SLOT_TEAM[oid]]`）照实填。 |
| 5 | **幽灵旗（部分修复）** | `9b9e896` | `#1` 条目 `manorID` 改发**活旗 id**（`manor_id_of(idx)`）——IDA 证实客户端**用条目 id 建旗、格子按条目序号归属**，两者分叉会产生"有格子但玩家没绑"的旗。⚠️ **仍有残留**（见 §2）。 |
| 6 | **Field 重启默认限时模式** | `5d05233` | `__main__` 启动时把 `saves/field_mode.json` 写成 `{mode:1}`（限时）→ 客户端自动重连不再被塞进上次的团战局（团战有"非同时进场/挡人"逻辑）。World 开局仍可覆盖。 |
| 7 | **`#1` 迁移旗补发**（后因团战错色**已 revert** `b8e58f7`） | — | 记录教训：`broadcast_manor_cells` 用 `TEAM_COLORS[manor_index]`（坑位号），**团战**里 `team != manor_index` → 广播给所有人会错色/重复。 |

**模式口径（用户 2026-10-11 口径）**：对外**只用"限时 / 团队"两大模式** —— `#1` 的 `+9 roomType` = **1 / 2**、
时长 **240s / 300s**，与官方 `config/scene_list.xml` 一致 ✓（13 限时现金赛暂并入限时；7-8/9-10 将来做，**8/10 本质同团战**）。

---

## 1. ★下一轮主攻：**用 re0hook 做"轨迹线同步"**

### 目标 / 现状
- 症状：**断线重连后，重连者看不到（别人）正在画的"线"**（`Position Not Line` 同源）；自线也可能画不出。
- **用户线索（2026-10-11，重要）**："重连方看不到对方的线，但对方**经过一块与其颜色相同的 AI 领地**时，
  重连方突然就能看到了" ⇒ 客户端的"线"显示**与"该玩家的旗/颜色识别"强相关** ⇒ **先把对方的旗按同一 id/颜色建好，再喂线**，很可能一并解决。

### 路线（已定）：`F2C #0x40 LineSync` 独立消息 + re0hook 里的 C handler（**不动核心协议**）
- 为什么不用 `#1` 的玩家记录段：IDA 证实它本就该带线数据（`1B+4B+4B+217B ctx…`），但**服务端从未发过**这段，
  客户端越界读靠"流尾零填充"侥幸；**任何追加字节都会让它循环失控/卡死**（`9afadb9` 两次实测崩，已 revert `4e7edbc`）。⇒ **`#1` 不可安全改**。

### 客户端（re0hook，C 代码；库已就绪且已验证"运行时补丁在 Houdini 下会执行"）
- 注入机制：`DT_NEEDED libre0hook.so`（相对名，双包通用；`.dynamic` 空槽）——见 12 与 `re0hook/README.md`。
- 需要的地址（**均为父库偏移**，IDA/capstone 复核）：
  - `CGameConnToField::RegisterMsgCmd` `0x389844`（`vector<CMsgFunction>`、**20B/id**、按 id 稠密注册 + `size==id` 断言）
    → 在**注册完之后**追加 id `0x40` 的表项（或运行时改容器）。
  - 取玩家：`CGameScene::GetPlayerByObjectID` `0x3365C4`（`r0=scene, r1=oid`）。
  - 取单元：`CGameScene::GetLineUnit`/`GetPeerUnit`（`0x336672`/邻近，`#1` handler 内用法见 §3）。
  - 建线：`CManorClient::CreateManorLine` `0x392B04`（`new(0x2C)` + ctor `0x392AE0`）；`CreateLineFromCrossPos`/`0x33DEC4` 亦可用。
  - 加格：`CManorLine::AddUnit`（客户端覆写 `0x392CE4`，尾调基类 `0x33E38A`）。
  - 挂线：`CPlayerClient::SetCurLine` `0x394EDC`（**仅一条** `str.w r1,[r0,#0x168]`）。
- 线对象的 vtable：vptr = `*(GOT@0x558650)+8`，vtable base `0x54A970`。

### 服务端
- 用 `sess.trail / trail_set`（**已跟踪**）在**入局/重连时只给本人**下发各玩家当前线格：`[0x40][u8 oid][u8 n][n×(u8 x,u8 y)]`（≤255 格/条，多条同 oid 累加）。
- 清线（线被消费/切断 → 撤格）另行设计；先只做"**补线**"。

### 验证顺序（吸取 A1 教训）
① 只恢复"**别人**的线"（先不碰自线）；② logcat 探针打 `oid/n/首格`；③ 迟到者/重连者掐线重进看线回来；④ 再谈清线与自线。

---

## 2. 仍未解 / 已知残留

- **幽灵旗残留**（用户 2026-10-11）：`#1` 的 `manorID=活旗 id`（`9b9e896`）修了一部分，但**重连后旧领地仍可能变幽灵**
  （现象：能看见格子、却划不出线、死亡不消失；重生新领地会压住它一部分）。
  下一步（IDA）：查客户端 `#1` handler 内**"网格 → 建旗"**与 `CManor::RemovePlayer(0x33E90E)`（**5 处** xref）的调用条件，
  定出"让对端删旗"的正规做法；备选：入局后对**所有人**做一次"按活旗 id 的全量 `#17` resync"。
- **出局结算"领地分"口径**（搁置）、**击杀归属偶发错**（搁置）。
- **特殊房间模式** 7-8 / 9-10 / 13（将来；8/10 复用团队分派）。
- 服务端杂项：托管**跑 AI 逻辑**、结算页**个人战绩**、团战领地**随机化**、`C2F #5 ExitRoom`、死代码、KCP 小项、`MatchMode`、World 社交/组队。

---

## 3. 关键机制 / 逆向铁证（速查）

- **`#17`（NotifyManorCreate）** `0x3883A4`：`Scene->vtable[252](scene, id, +5(pos), +9(size), +13(val), +17(color))`
  —— **颜色只来自载荷 `+17`**（客户端不按 id 取色）。
- **`#1`（AnswerJoinRoomSucceed）** `0x388C4C`：条目 **`[u32 manorID][u8 color]`** + `u8 nPlayers` + 玩家记录段（`1B/4B/4B/217B ctx…`，**服务端从不发**）；
  **格子由客户端按"条目序号"从 RLE 网格（高 nibble=manor 索引）挑**；本机自己的旗会被 `build_join_grid` 剔除、靠 `#17` 补发。
- **`#3`** = `[3][oid][killer]` → 客户端 `CGameAppClient::NotifyPlayerDie`（**死亡表现**，不是销毁）。
- **`CManor::AddManorUnit` peer-kill** `0x33E55C/E560` 读 `[owner+0x124]`（owner 可 NULL → fault 0x124）；re0hook 首个补丁已守此点（`hits=1` 实测执行 ✓）。
- **re0hook**：`DT_NEEDED` 注入 + 构造器运行时打补丁；实测 **Houdini 会执行运行时写入的 trampoline** ✓；心跳/计数日志见 `re0hook/README.md`。
- **`#1` payload 硬上限**：shell 帧 `sizeHi≤3` → **≤1023B**（超限会流错位；线格预算 3B/格）。

---

## 4. 运行 / 部署（本轮经验）

- 三服：version `18080` / world `15062`（`RE0_TEAM_SPLIT=1`）/ field `15063`（`--team-split`）；**Start-Process 后台**（重启电脑后需重拉）；
  field 启动会写 `saves/field_mode.json={mode:1}`（**重启默认限时**）。
- MuMu（`emulator-5558`）；`adb root` 后需重加 `adb forward tcp:8787`（MT MCP）。
- 客户端 `.so` 改动**必须封包**（`files/modules/` 只是缓存，启动即被 APK 覆盖）；包体放 `re0_apks/`，用最新 mtime。
- 日志：Field `logs/field/*.log`；客户端 `/storage/emulated/0/Android/data/<pkg>/files/log/YYYYMM/`（含 `_Err_`）。

## 5. 本轮提交（新→旧，节选）

server：`221a07c`(docs nRoomType 口径) `d26d2e1` `5d05233`(重启默认限时) `e10b27c` `2c74e55`(开局误击杀两修) `b2a60b5` `ddcc7e5`(团战平分)
`4392d9e`→`3a06f46`/`c354a2c`(平分改动与其回退) `b8e58f7`(revert 迁移旗广播) `7cf5ff3` `f258bf3`(color 更正) `806eed0`(revert) `9b9e896`(幽灵旗)
`21c2253` `527fbc8`(hasLine 误解→后更正) `c68f2d0` `4e7edbc`/`50b4f72`(线同步 `#1` 路线放弃) `ab51431`(规则B门槛)。
client：`ef82ad7` `fa9bf16` `0a68658` `fef8421` 等（re0hook 心跳/标记路径/文档）。
docs：`221a07c` 系、`2ef9f8f` `8ceba4f` `bbc6775` `7bcd0b5` 等。
