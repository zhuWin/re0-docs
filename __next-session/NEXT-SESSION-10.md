# 交接 10（2026-10-10，**草稿**）—— 断线"托管"（去 AI 顶替）+ 轨迹线同步探路（A1 失败 → A2）

> **草稿**：由 Agent 本轮（第 10 轮）末尾撰写待用户校阅；上一份见 `NEXT-SESSION-9.md`（已定稿，勿改）。
> 服务端仓库 `Re0_dedicated_server` / 客户端 `Re0_dedicated_client` / 文档 `docs`；改动已提交、**未 push**。
> 约定（同前）：客户端同包名打补丁、Lua 走 overlay；每轮新 `NEXT-SESSION-<N>`；**代码+changelog+TODO 同一笔提交**；
> 妥协代码 `HACKHACK yyMMddHHmm <提交者>`；不 push；Agent 作者 `re0-dev <me@mizukoud.icu>`，用户 `zhuWin`。
> **提交信息格式（本轮用户纠正）**：短 `Scope: 简述`（如 `Limit: …` / `Global: …` / `Trail: …`）+ 少量要点，
> 不要一长行流水账（参照 `77bf8e8` 之前用户提交与 `zhuWin` 的 `docs: …` 风格）。**历史哈希被 changelog 引用，不回改旧提交。**

## 0. 本轮主线（速览）

1. **`fault 0x124` 根因定位（IDA）**：t23(11:22)/t25(12:14) 同一崩溃——栈对齐后 guest 地址同为文件偏移
   **`0x33E560`**（`CManor::AddManorUnit` 内 `LDR.W R2,[R0,#0x124]`，旁 `0x33E55C LDR.W R3,[R1,#0x124]`）。
   对应伪代码 **peer-kill 分支**：取"对方单元所属旗的 owner 玩家"（vtable[1]）后**无 null 检查**就读 `[v+0x124]`
   → owner=NULL 时即 `[null+0x124]`。触发于收到一批 `#17`（重连领地补发）。`2812f10`（重连不向他人补发）规避，**待复测**。
2. **t27 `fault 0xc`（铁头击杀被 AI 顶替的角色 → 击杀者崩）根因 + 修复**（`75cb9bc`）：
   `_limit_ai_ramp()` 曾**沿用掉线者旧 manor id**；对方客户端处理 `#2`(AI，同 objectID) 时先 `RemovePlayer(旧真人)`
   把旧旗删空（`vtable[6]`）→ AI 绑到**已释放**对象 → 击杀时 `RemoveLinesByPlayer` 读 `[manor+0x2C]==0` → fault 0xc。
   **修**：AI 一律 `alloc_manor_id()` 新建旗（先 `#17` 后 `#2`）；无空地跳过。用户实测：**该崩溃消失 ✓**。
3. **断线"托管"（去 AI 顶替）**（`b31cacc` + `e852f31`）：用户口径（TODO 首条）——掉线真人**不应**被销毁后由新 AI 顶替。
   会话 30s 回收时**任何模式**（团战同样适用，用户明确）：**保留坑位与角色**（`MATCH.reals` 留旧会话 +
   `MATCH.trusteeship` + `disconnected=True`）→ 对方客户端那份角色原样保留（停留不动）；AI 渐增/占位补位跳过该坑。
   **待复测**。
4. **重连沿用断线前位置**（`b31cacc`）：`_reuse`/`_prior` 时继承旧会话 `last_px`（修"断线重进本机被重置到出生点、
   对方仍在原位置"）。**待复测**。
5. **重连继承旧轨迹**（`b60d5b4`，保留）：`self.trail/trail_set = _prev.*`——换会话会丢服务端轨迹数据（影响判死）。
6. **轨迹线同步（用户选 A）——A1 失败已回退**（`54b8362` 试作 → `b60d5b4` 回退）：A1=重连时把每个真人**当前轨迹**
   压成轴对齐 `#4` **只发给重连者**，靠本地模拟重画线。实测：**双方线都没回来**；且**自身 `#4` 回放疑致客户端卡住→被系统杀**
   （无 tombstone = ANR）。→ **彻底解决须 A2（客户端注入）**。
7. **A1 失败的关键线索（客户端错误日志）**：`/storage/emulated/0/Android/data/<pkg>/files/log/YYYYMM/
   CGameAppClient_Err_*.log` 里出现大量 **`Position Not Line : <cur.x>,<cur.y> : <to.x>,<to.y> : <from.x>,<from.y> : <speed>`**。
   该字符串在 **`CPlayer::OnSetPosition`（`0x343488`）** 内：`if (cur != to) PrintStack + 打印`（`0x34357e`）——
   **远程玩家确实有"线"，且 `#4` 会喂线**，但客户端要求"新位置与当前线上状态一致"，A1 从 `trail[0]` 回放
   （客户端此刻在 `last_px`）第一跳就"不在线上" → 失败。**（→ 也许仍可用"把 `#2` 位姿设到轨迹起点、再回放"的 A1' 变通，见 §5。）**

## 1. 关键机制（本轮新增/再确认）

- **`CManor::AddManorUnit`（`0x33E424`）peer-kill 分支**：`GetPeerUnit` → 取 peer 旗 owner 玩家（vtable[1]）→ **无 null 检查**读
  `[owner+0x124]`（`0x33E55C/E560`）→ owner=NULL 即 **fault 0x124**。凡收到 `#17` 批量建格都可能踩到。
- **`CManor::RemovePlayer`（`0x33E90E`）**：`RemoveLinesByPlayer` → 从玩家集移除 → `player+0x124=null` →
  `if (*(this+0x4C)==0) vtable[6](this)`（删空旗）。**`CManor::C1`/`~CManor` 都把 `+0x2C` 置回 `this+0x24`**
  （合法空态）；只有**未构造/已释放**对象才为 0 → `RemoveLinesByPlayer` 的 `[manor+0x2C]==0` 即 **fault 0xc**。
- **消息派发（为 A2 铺路）**：`CGameConnToField::RegisterMsgCmd`（`0x389844`）运行时构建全局派发表
  （`vector<CMsgFunction>`，`GetMsgFunction()@0x3889c4`）；表项 **20B/id**：`{+0 CheckMsg<T>, +4 OnMsgCommand<T>,
  +8 ?, +12 size, +16 name}`；索引 = 消息 id（**u8**）。`#17` → `0x3883a4`。
- **线对象/创建**：`CManor::CreateManorLine(player)`（`0x33dd28`，**无入站消息 xref**，纯虚）→ 客户端覆写
  `CManorClient::CreateManorLine`（`0x392b04`）= `new CManorLineClient(0x2C)` + 构造；加格 `CManorLine::AddUnit`；
  挂到玩家 `CPlayerClient::SetCurLine`（`0x394edc`）。**`InitLineRhythmID`（`0x4a19ce`）是配置常量**（`CSnakeConstant::OnLoadedEnd`），非消息字段。
- **`#4` 与线**：`CPlayer::OnSetPosition`（`0x343488`）内维护远程玩家的线；对"落点不在线上"打印 `Position Not Line`（见 §0-7）。
- **限时房角色色 = 0**（客户端设计，`CPlayerClientLua:OnInsertToScene`）；领地上色走 `#17` `+17`。
- **崩溃签名速查**：`0x0C`+`edi=&RemoveLinesByPlayer`=空旗被删后复用；`0x124`=空玩家 `+0x124`（`AddManorUnit` peer-kill）；
  `0x1/0x5`+`CManorLine::~CManorLine`=拆场/空线。**注意**：Houdini 翻译下 PC 可能落在匿名段(不可符号化)——
  用**栈上 guest 返回地址**（模块内偏移）符号化，`_crash/parse_tb.py` 已备。

## 2. 当前状态 / 未完事项（以两端 `TODO.md` 为准）

- ✅ **用户已确认**：AI 顶替崩溃消失（`75cb9bc`）；第二位进场初始领地颜色正确（`1a7e5e2`）；重连不再**即时**崩（`2812f10`）。
- ⏳ **待复测**：断线托管（不再 AI 顶替、角色原地保留）；重连沿用断线前位置；团战在"全局托管"下无回归。
- ❌ **仍未解**：
  - **轨迹线同步**（迟到者/重连者看不到/丢失在画的线）——A1 失败，须 A2（或 A1' 变通，见 §5）。
  - **死亡时对方客户端领地把不消失**（限时应清地）：服务端 `clear_manor_cells` 只清自身数据，未给对方发清除指令。
  - **重生后本机画不出轨迹线**（对方能看到）：疑重生后本机权威状态未复位。
  - 重连者移动后 **线不再同步**（同"线同步"根因）。
- 其他（TODO 已记）：排行榜刷新时机；`C2F #5 ExitRoom`；`C2F #3` 语义；死代码清理；KCP 小项；`MatchMode` 抽象；
  `nRoomType=8/10` 预留；结算页个人战绩/皮肤；击杀全场 HUD；社交/组队（TODO 里用户已列）。

## 3. 运行 / 部署（本轮补充）

- 三服：version(HTTP **18080**)/world(TCP **15062**)/field(UDP **15063**)；启动见 `docs/server-startup.md`
  （World 需 `RE0_TEAM_SPLIT=1`；Field `--team-split`）。自测：`python -m server.selftest.smoke_field7`（41 例）。
- **客户端日志（本轮新发现，排查神器）**：`/storage/emulated/0/Android/data/<pkg>/files/log/YYYYMM/
  CGameAppClient_*.log` 与 **`CGameAppClient_Err_*.log`**（`<pkg>` = `com.shandagames.bop` / `…bop.bilibili`）。`adb pull` 直取。
- **tombstone**：`adb root` → `/data/tombstones/` → `adb pull`；`_crash/parse_tb.py` 符号化（含栈候选）。
  ⚠️ `adb root` 会重置 `adb forward tcp:8787`（MT MCP）→ 重加。无 tombstone 的原生现象多为 **ANR 被系统杀**。
  本轮/上轮留档：`_agent-sandbox-network/_crash/tombstone_16..27`。
- 客户端打包：严格按 `CONTRIBUTING.md`（最新 APK=`re0_apks/` 最新 mtime；**直接改完整 APK**；`gamma_formats.py`；
  查 filelist；MT MCP `http://127.0.0.1:8787/mcp`；`adb shell pm install -r <设备路径>` + 清缓存）。

## 4. 本轮提交（server，新→旧）

`b60d5b4` 回退 A1 + 保留重连继承轨迹 ｜ `54b8362` A1 试作（#4 回放）｜ `e852f31` 托管改**全局**
｜ `b31cacc` `Limit:` 托管（去 AI 顶替）+ 重连沿用断线前位置 ｜ `75cb9bc` 修 t27（AI 顶替须新建旗）+ fault 0x124 根因。
（上一轮：`2812f10`/`1a7e5e2`/`dbda12c`/`9c5ce62`/`dd6c4b6`/`664361a`/`7d2c753`/`2d11567`/`4282940`/`bbc1f24`/`4756737`/`485dfcd`。）
**docs**：本轮新增 `NEXT-SESSION-10.md`（本文，草稿）；`server-startup.md` 指针待改 10。**client**：本轮未改动。

## 5. 下次接手推荐顺序

1. **复测本轮**：① 断线→不再 AI 顶替、角色原地保留、重连位置对齐；② 团战在全局托管下无回归。
2. **轨迹线同步**——先试 **A1'（更省的 A1 变通，零补丁）**，不行再上 **A2（客户端注入）**：
   - **A1'**：重连时**先把该玩家的 `#2` 位姿设到其"线起点"**（`trail[0]`），**再**把轨迹压成 `#4` 回放到当前格
     （`trail[-1]==last_px`）；这样第一跳才"在线上"（对应 §0-7 的 `Position Not Line` 校验）。
     ⚠️ 本机自线仍是难点（`#4` 对自身有副作用，A1 已出现 ANR）——**自线可先不做**，仅恢复"别人"的线。
   - **A2**（彻底）：给 `CGameConnToField` **注入新消息**（如 `#0x40 LineSync`）handler：按 `objectID` 取玩家 →
     `manor->CreateManorLine(player)`（`CManorClient::CreateManorLine@0x392b04`）→ 逐格 `CManorLine::AddUnit` →
     `CPlayerClient::SetCurLine`；服务端在重连/迟到/跨端下发线格，并设计**清线**。派发表见 §1。需 code cave+trampoline。
3. **死亡清地不同步**：限时死亡时向**其他客户端**发清除指令（清格/重建空旗），使对方画面同步消失。
4. **重生后本机画不出线**：抓重生瞬间的客户端日志/`C2F #12` 对照，查本机权威状态复位。
5. 杂项：`C2F #5 ExitRoom`/`#3` 语义；死代码；KCP；`MatchMode`；`nRoomType=8/10`；结算页个人战绩/皮肤；社交/组队。
