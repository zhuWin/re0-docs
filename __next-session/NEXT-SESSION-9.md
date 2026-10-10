# 交接 9（2026-10-10）—— 限时赛/FFA 联调：对撞/迟到/重连/结算崩溃根因 + manorID-per-life

> 上一份见 `NEXT-SESSION-8.md`（**已封存，勿改**）。本轮（第 9 轮）**未完成**（用户测试仍在继续）。
> 服务端仓库：`Re0_dedicated_server`；客户端仓库：`Re0_dedicated_client`；文档仓库：`docs`。所有改动均已提交（**未 push**）。
> ⚠️ **两端 `TODO.md` 本轮由用户大幅补充**（限时赛详细规格、社交、队伍等）——**接手先通读 TODO**，本文只列主线。
> 约定：客户端同包名打补丁、Lua 改动以 overlay 存 `Re0_dedicated_client`；每轮结束写新 `NEXT-SESSION-<N>`（上轮封存）；
> **代码 + changelog + TODO 写在同一笔提交**；妥协代码标 `HACKHACK yyMMddHHmm <提交者>`；Git **不要 push**；
> Agent 提交作者 `re0-dev <me@mizukoud.icu>`，用户提交用全局 `zhuWin`。

## 0. 本轮主线成果（速览）

1. **限时赛 / FFA（nRoomType=1）首版**（`485dfcd`）：World 按连接 `CCreateTeam.nType` 分派（`eMRT_Limit(0)` →
   写 `saves/field_mode.json{mode:1}` + **立刻** `#17`+`#4`，无匹配队列/无预备窗）；Field `_apply_mode()` 重绑
   10 人各自一方（`colourtable.txt` 取色、10 出生点）、`nLimitTime=240s`、`nLimitAi=9`、AI 渐增时间线、不判灭队、
   结算按个人名次。**入口链路**：`CGameStartLua:OnEnterLimitTime` → `CCheckEnterRoom{roomType=1}` → `#58` →
   `CCreateTeam{nType=eMRT_Limit}`（限时窗的匹配子窗仍会发 `CStartMatchTeam`）。
2. **初始领地 = 每人 5×5**（`bbc1f24`，用户在二测澄清"正常 solo 是 5×5"）：`TEAM_HALF=2`（团队仍 6→13×13）。
   上一版误改 1 格已纠正。**出生点附近找整块 (2*half+1)² 空地**，找不到 → 出局。
3. **死亡 = 领地消除 / 重生 = 新建领地**（`bbc1f24`）：撤销"限时赛对真人不发延迟 destroy"的 HACKHACK；
   `_kill_broadcast` 死亡时 `clear_manor_cells()` + `manor_live.pop()`；重生 `create_initial_territory()`：
   清旧格 → 出生点附近找空地 → 写入 + **一条 `#17`**（`size=80`=5×5）广播；**无空地 → 出局**（`#16`+立即结算）。
4. **`#17` 参数 IDA 复核**（`bbc1f24`）：`CManor::Init` @`0x33de30` → `CManor::AddManorUnit` @`0x33e424`：
   **`+13` = unit valuation**（进 `CManorUnit::SetValuation`，**不是颜色**，填 0）→ 老"幽灵长条/假领地"根因确认；
   颜色只在**新建 manor** 时取 `+17`；`size=16`→1 格、`size=80`→5×5、`size=208`→13×13（以 (x,y) 为中心）。
5. **AI 名字** `AI_<第几位>_<aiconfig nID>`（`bbc1f24`；如 `AI_1_11`/`AI_4_25`，本局生成顺序）。将来素材就绪换 `name.txt`。
6. **对撞规则：静止豁免**（`4282940`）：对方 >`COLLIDE_MOVE_WINDOW_MS=1200ms` **没有位移上报**（`last_move_ms`，
   只在 `C2F #2` 的 pos 真正变化时刷新）→ **不算对撞**（"走进对方领地、从站着一动不动的对方身上经过"不杀也不被杀，
   与"经过 AI"一致）；**双方都在移动**的相遇/对穿仍**双方同死**。`check_collide_kills`（5Hz 兜底）同口径。
7. **tombstone 符号化方法 + 崩溃根因（本轮最重要）**（`dd6c4b6`）：
   - 方法：`edi/ebx` 等寄存器里的**guest 代码地址**（Thumb 位=1）− 该 so 的**映射基址** = **文件偏移**；
     guest 栈附近 4 字节小端值（Thumb）同理；再用 IDB `functions.get_at(offset)` 符号化（`_crash/parse_tb.py` 现成）。
   - **链**：`Lua OnDie` / `OnRemoveFrScene` → `CPlayerClient::OnDie` / `CPlayer::OnRemoveFrScene` →
     `CManor::RemovePlayer` → `CManor::RemoveLinesByPlayer` → 读行容器头 `[manor+0x2C]`（**=0**）→ `sub_43BF2C(0)`
     读 `[0+0xC]` → **fault 0xC**（t16/17/18/19/20/22 同签名）。
   - **机制**：`CManor::RemovePlayer`（`0x33e90e`）在**玩家数归零**（`[manor+0x4C]==0`）时尾调 **`vtable[6]`**
     （`0x33E9B2 LDR R3,[R5,#0x4C]` / `0x33E9B4 CBNZ R3,locret` / `0x33E9BE LDR R3,[R3,#0x18]` / `BX R3`）
     = **删除该旗**（"死亡后领地视觉消失"就是这条）；我们**随后用同一 manorID 重建（`#17`）** →
     `CGameScene::AddManor` 按 id 查树 → 命中**已被释放**的对象 → `Init` 往已释放内存写 unit、新玩家也按 id 绑过去
     → 之后再移除该玩家即崩。**团战每旗 2 人、死后旗不空 → 从不触发**（这就是团战一直稳的原因）。
8. **manorID-per-life（A 方案，用户决策；`9c5ce62` + 补漏 `dbda12c`）**：
   - `MATCH.manor_live`（索引→当前客户端 manorID）/`manor_ids_used`；`alloc_manor_id(index)`：**首次用基 id**
     （=索引+1，与 `#1` entries 的 4bit index 映射对齐），其后**从 11 起取本局未用 id**；
   - **死亡**（限时赛）→ `manor_live.pop(index)`（该旗已被客户端删除）；重生 / AI 重生 / AI 上场（旗已删）→
     `alloc + create_initial_territory(manor_id=...)`；`#2` 的 `team_id` 全线改用**当前 manorID**（`manor_id_of()`）；
   - **`#1` 网格** `build_join_grid(own_index)`：把"已迁移（manorID≠索引+1）"**以及本机自己的旗**的格子**剔除**，
     改由 `#17`（`broadcast_manor_cells(..., only=self)`）补发（网格 4bit index 只能映射 entries 基 id）；
   - **配套（关键）**：客户端 `CGameScene:GetPlayerInfo().m_nManorID` = 存档 `SPlayerContex.SPC_TEAM_ID`（`#2` 整份下发
     ctx）→ **换 id 必须同步改写它**：`ctx_with_team(ctx, team, manor_id=self.manor_id)`（join/respawn 都传）。
     否则角色仍绑旧（已删除的）旗 → 领不到领地/画不出线。
   - **效果**：旧 **fault-0xC 家族消失** ✓；但出现**新签名**（见 §2）。
9. **入局才建领地（用户口径；`7d2c753`）**：`territory_reset()` 不再预建；**真人入局 / AI 渐增 / AI 重生**时才建；
   团队战：每队**首个上场者**（真人或占位 AI）建旗，第二人入局恢复 **85/84 棋盘平摊**；真人入局时补齐**纯 AI 队**的旗；
   `#1` grid = `MATCH.territory` / `build_join_grid`（`build_manor_entries()` 单独出条目段）。
10. **轨迹线（两块）**：
    - **"旧线切不掉"**（`7d2c753`）：客户端 patch 把**轨迹线单元**也当 manor unit 经 `C2F #12` op=1 上报
      （日志实证：一条横排 21 格 = 玩家身后那条线）→ 线格被当"自己领地" → `advance` 提前清 trail → 线还在画但切不了。
      修：`#12` **op=1 若该格在当前 `trail_set` 里 → 不写 TERRITORY**（只当轨迹）/ `op=2` 同步 `trail_set.discard` /
      `advance` 路径 1、2 对"还在自己 trail 里的格"**豁免**。→ **用户确认"新旧线都能切" ✓**
    - **"必须靠近切才有效"**：服务端逐格补轨迹上限 **`64 → 512`**（`9c5ce62`）——长滑动远端线段也能进服务端轨迹。
    - **遗留**：迟到者/重连者**看不到别人正在画的线**（协议没有轨迹同步；`#17` 的 `valuation=3`
      （`InitLineRhythmID=3`）是可行路径，但必须解决"清线"，否则线会永久残留）。
11. **迟到者（顶替占位 AI）**（`2d11567`）：坑位**优先"从未放过 AI"**（`ai_spawned/AI_POS/ai_dead_until` 全空）；
    顶替时在 `#1` 前按**标准出生点重建** 5×5 且玩家位置对齐；重建 `#17` 广播排在 `#2` **之后**（否则被对方客户端
    处理"顶替 `#2`"时的 `RemovePlayer` 清掉）；AI 生成到空领地坑位时补建。**用户复测：晚进领地/位置正常 ✓**
12. **重连（`/ForceCloseField`）**：
    - `664361a`：重连时在 `#2` 之后 `broadcast_manor_cells(..., skip=self)` 补发**全量**领地格（修"对方一侧领地丢失"）。
    - `2812f10`（**规避崩溃**）：`_reuse`（或 `_prior` 且坑位没被 AI 顶掉）时**不向其他客户端广播重建 `#2`**——
      对方客户端对"同 objectID 已存在"的 `#2` 会先 `DestroyPlayer + CManor::RemovePlayer` 再重建，**实测就在这步崩**；
      他们那份旧角色本来活着（人没死、旗还在），后续 `#4` 会按同一 objectID 移动他；同时跳过 `broadcast_manor_cells`。
      被 AI 顶掉坑位时仍照常广播。**待复测**。
13. **颜色查证**（`dbda12c`/`1a7e5e2`）：客户端 `CPlayerClientLua:OnInsertToScene` —— **只有 `eRT_Team`/`eRT_TeamSecret`
    房**才把角色颜色取成 `self:GetManor():GetColorID()`，**限时房 `eRT_LimitTime` 恒 `nColorID=0`** →
    "限时房领地色≠角色色"是**客户端设计**（不是我们下发的颜色问题）。用户另反馈"**第一次（入局时）初始领地颜色对不上、
    重生后的旗颜色正确**" → 判定为"入局靠 `#1` entries/grid 建旗 vs 重生靠 `#17` 建旗"的差异 → `1a7e5e2` 把
    **入局建旗也统一走 `#17`**（`build_join_grid(own_index)` 连本机自己的旗一起剔除 + `only=self` 补发）。**待复测**。
14. **测试**：`server/selftest/smoke_field7.py` 本轮从 32 → **41 例**（新增：对撞静止豁免、迟到者建旗顺序、
    线单元过滤/advance 守卫、重连补发全量领地、manorID-per-life + 迁移旗剔除）。

## 1. 关键机制（本轮新增 / 再确认，务必记住）

- **`#17 CF2C_NotifyManorCreate`（18B）**：`[17][u32 manorID][i16 x(px)][i16 y(px)][u32 sizePixels][u32 unitValue][u8 color]`。
  handler `0x3883a4` → `CGameScene::AddManor` `0x338fec` → `size!=0` → `CManor::Init`：以 (x,y) 像素为中心填
  `size/16` 格见方（**16→1 格 / 80→5×5 / 208→13×13**）；`+13` = **unit valuation**（**不是颜色**，填 0）；
  颜色只在**新建 manor** 时取 `+17`（已存在则复用原色）。manorID 已存在则复用（可反复追加填充）。
- **`#2 CF2C_NotifyPlayerCreate`（222B）**：`[2][u8 objectID][u8 type][u8 posX][u8 posY][0xD9 SPlayerContex]`。
  handler：`GetCharacterByID(id)` 已存在 → `if(old->manor) CManor::RemovePlayer(old->manor, old)` +
  `scene->DestroyPlayer(old)`；`memcpy(SPC, a2+5, 0xD9)`；创建于 `GetLogicCenterOnPixel(a2+3)`；`player->vt+192(a2[2])`
  （`type` 字节，我们一直填 **0**）。**角色绑定的旗 = SPC `SPC_TEAM_ID`(+8) = 客户端 `m_nManorID`**。
- **`CManor::RemovePlayer`（`0x33e90e`）**：→ `RemoveLinesByPlayer` → 从玩家树删 → `player+0x124=null` →
  `if (manor+0x4C==0) vtable[6](manor)`（**删除空旗**）。
- **`CManor::RemoveLinesByPlayer`（`0x33e8b0`）**：遍历"线容器"（头 = `[manor+0x2C]`；**合法空态应 = `manor+0x24`**，
  见 `CManor::C1E` 构造 + `RemoveLine` 空表分支）→ `sub_43BF2C` 首指令读 `[node+0xC]` → 头为 0 → **fault 0xC**。
- **崩溃签名速查**：
  - `fault 0x0C` + `edi`=&`RemoveLinesByPlayer`：**旧家族**（空旗复用）→ 已由 manorID-per-life 消除；
  - `fault 0x124`：读**空玩家指针**的 `+0x124`（manor 字段）——客户端拿到 null player 后取旗（t23/25/26，重连/结算场景）；
  - `fault 0x1/0x5` + `CManorLine::~CManorLine`（`0x33e650`）：结算拆场/空线（t21/t24）。
- **`advance`（服务端轨迹维护）**：路径式——自己领地→闭环；敌方领地→撞墙；回退→收线；自交→闭环；否则加尾。
  **逐格补格上限 512**；轨迹只在 `C2F #2` 的"上一位置→当前位置"之间补（**不朝 target 预走**）。
- **`C2F #12`（方案C 客户端上报）**：`[12][u8 count][x,y,op]*`，op=1 进 / op=2 出；服务端 `TERRITORY_OWNER` 按
  "同队首次上报者"。**客户端会把轨迹线单元也当 op=1 报**（已过滤，见 §0-10）。
- **`CPlayerClientLua:OnInsertToScene`**：限时房不取旗色（`nColorID=0`）；团队房才 `GetManor():GetColorID()`。
- 跨进程落盘时间戳必须 **epoch 毫秒**（`now_ms()` 带 `&0xFFFFFFFF` 是内部计时）。
- 限时赛出局条件：**重生时出生点 ±24 方环内找不到整块 5×5 空地**（`_find_free_square` → `None`）。

## 2. 当前状态 / 未完事项（以两端 `TODO.md` 为准）

- ✅ **用户已确认**：入局才建领地（不再有"无人坑位的空白领地"）✓；排行榜正常 ✓；**新旧轨迹线都能切** ✓；
  晚进者领地/位置正常 ✓；入局后本地能拉线成领地（认领已通）✓；**团战没问题** ✓；空地正面对撞双方均死 ✓；
  多轮"倒计时结束双方结算正常" ✓。
- ⏳ **待复测（本轮最后两改）**：
  1. **重连不崩**（`2812f10`）：`/ForceCloseField` 后对方是否还崩、是否还会被 AI 顶替、重连后本地能否拉线；
  2. **入局旗颜色**（`1a7e5e2`）：与重生后的颜色是否一致；
  3. 结算崩溃（可能与 1 同源，修好 1 再看）。
- ❌ **仍未解**：
  - **重连 → 对方客户端崩溃**：t25/t26 = **fault 0x124**（空玩家 manor 字段）。`2812f10` 是**规避**（不发重建 `#2`），
    若仍崩 → **B 客户端补丁**（见下）或先抓 `logcat` 找"客户端不存在的 objectID"（可能是 `#2/#3/#19/#16` 之一引用了
    客户端没有的玩家）。
  - **结算崩溃**：t24 = `CManorLine::~CManorLine`（fault 0x5）、t26 归 0x124 家族。
  - **迟到者/重连者看不到在画的线**（协议无线同步）。
- ⚠️ **备选 B（客户端补丁，未开工）**：`CManor::RemovePlayer` 尾 **`0x33E9B4` 的 `2b b9`（`CBNZ R3, locret`）→
  `B locret`（`05 e0`）** = **不再删除空旗**（对象保留 → `#17` 复用安全）。注意：同一分支也是"死亡清地"路径，
  需另行补偿清地（否则领地不会消失）；或给 `RemoveLinesByPlayer` 加"表头==0 → 直接返回"守卫
  （该函数仅 `0x40` 字节、函数间无空隙 → 需 trampoline/cave）。
- 其他（TODO 已记）：轨迹线同步（`#17` valuation=3 + 清线方案）；排行榜刷新时机；`C2F #5 ExitRoom`；
  `C2F #3` 语义；死代码清理；KCP 小项；`MatchMode` 抽象；`nRoomType=8/10` 预留（World 开局前定队/成员 → roster 带 `team_id`）；
  `jinengjiacheng` HUD 肉眼验证；击杀全场 HUD 广播；结算页个人战绩/皮肤。

## 3. 运行 / 部署（本轮经验）

- 三服：version(HTTP **18080**) / world(TCP **15062**) / field(UDP **15063**)；命令见 `docs/server-startup.md`。
  （World 需 `RE0_TEAM_SPLIT=1`；Field 需 `--team-split`。）
- 自测：`python -m server.selftest.smoke_field7`（**41 例**，离线，`server/` 为工作目录）。
- 日志：`Re0_dedicated_server/logs/<类型>/`（自建日志，stdout+文件即时 flush）。
- **tombstone 取用**：`adb root` → `adb pull /data/tombstones/tombstone_N`；
  解析：`python _agent-sandbox-network/_crash/parse_tb.py <file>`（打印模块映射、寄存器文件偏移、栈候选）。
  ⚠️ `adb root` 会重置 `adb forward tcp:8787`（MT MCP）→ **重新 `adb forward tcp:8787 tcp:8787`**。
  本轮留档：`_agent-sandbox-network/_crash/tombstone_16..26`（+ `tombstone_*.pb`）。
- **IDA MCP（`tools.ida.*`）本轮末已不在工具目录**（`search({query:"ida"})` 只剩 browser 等）→ 需要 IDB 先确认可用；
  本轮全部结论已落本文 + changelog，**不开 IDB 也能继续**。
- 客户端打包（未改客户端时不用动）：严格按 `CONTRIBUTING.md`（源包=`re0_apks/` 最新 mtime；**直接改完整 APK**；
  `Gamma引擎相关/gamma_formats.py`；查 filelist；MT MCP `http://127.0.0.1:8787/mcp`；`adb shell pm install -r <设备路径>` + 清缓存）。

## 4. 本轮提交

- **server**（`main`，新→旧）：`2812f10` 重连不再给其他人发重建 `#2` ｜ `1a7e5e2` 入局建旗统一走 `#17` ｜
  `dbda12c` ctx `SPC_TEAM_ID` 跟随当前 manorID（+颜色查证）｜ `9c5ce62` **manorID-per-life**（+轨迹上限 64→512）｜
  `dd6c4b6` docs 崩溃根因 ｜ `664361a` 重连补发领地 ｜ `7d2c753` **入局才建领地** + 线单元过滤 ｜
  `2d11567` 迟到者（无 AI 坑位优先/重建/`#17` 排 `#2` 后）｜ `4282940` **对撞静止豁免** + tombstone 符号化 ｜
  `bbc1f24` 二测（5×5/重生建领地/AI 名/`#17` IDA 复核）｜ `4756737` 首测修复 ｜ `485dfcd` **限时赛首版** ｜
  `75b514b` 贡献指南。自测 **36 → 41 例**。
- **docs**：本轮新增 `NEXT-SESSION-9.md`（本文）+ `server-startup.md` 指针更新；上轮 `d211e1c`/`6dd7185`/`1a301e1`。
- **client**：本轮**未改动**（最近为 `e12e30d` 对战表情 overlay + 等长回封打包）。

## 5. 下次接手推荐顺序

1. **确认本轮最后两改**（`2812f10` 重连规避 / `1a7e5e2` 入局颜色），跑 §2 待复测清单；顺手复测团战（拒绝新玩家/三旗/85/84）。
2. **重连・结算崩溃**：若仍现 **fault 0x124**（空玩家 manor 字段）→ 上 **B 客户端补丁**（§2 的字节/走 MT 打包）；
   同时抓一次 `adb logcat` 找"客户端不存在的 objectID"来源（对象已销毁而消息仍在引用）。
3. **轨迹线同步**：让迟到者/重连者也能看到"在画的线"——两条路：① 服务端用 `#17` `valuation=3` 下发线格
   （必须配"清线"）；② 客户端把**实际线格**按 `C2F #12` op=1 全量带上、服务端把"活跃线期间"的 op=1 并进 `trail_set`
   （本轮已有 op=1 过滤骨架，改动较小）。
4. **杂项**：`C2F #5 ExitRoom`；`C2F #3` 语义；死代码清理；KCP 小项；`MatchMode` 抽象；
   `nRoomType=8/10` 预留；结算页个人战绩/皮肤；击杀全场 HUD。
5. **重合崩溃（团队战那类）**：有真 ARM 环境再复现；当前已被"撞线/对撞击杀"规避。
