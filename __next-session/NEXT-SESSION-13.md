# 交接 13（2026-10-10 深夜起）—— 轨迹线同步 A2：客户端侧逆向完成（实现待做）

> **草稿**（本轮进行中，2026-10-10）：本文由 Agent 在本轮中途撰写、**待本轮结束时定稿**；后续内容会随实现推进增补。

> 上一份 `NEXT-SESSION-12.md`（同目录）。本轮起手 = 12 §4.2「线同步 handler（C 版）」。**撰写时状态：逆向完成、
> 代码未动**（下一会话直接从 §2 实现）。
> 约定见 `CONTRIBUTING.md`（**changelog/todo 与代码分开提交**、每次更改注明哈希、**不要用 files/modules 热换**）。

## 0. 目标与路线（A2）
- 症状：迟到者/重连者看不到"别人正在画的线"；`Position Not Line` 线索表明"线"由 `CPlayer::OnSetPosition` 本地维护、
  且要求位置更新与线状态一致（A1 位置回放已失败；A1' 变通未试）。
- **A2**：客户端注入新消息 `#0x40 LineSync` 的 handler —— 按 objectID 取玩家 → `CreateManorLine(player)` →
  逐格 `AddUnit` → `SetCurLine`；服务端在**入局/重连时只给本人**下发各玩家的线格；清线另设计。
- 机制已具备：**re0hook 运行时注入已实测可用**（`hits=1` 证明 Houdini 会执行 C 库运行时写入的代码，见 NEXT-SESSION-12 §6）
  → handler 用 **C 写**（不用手写 ARM）。

## 0.7 ★决定性结论（2026-10-10 深夜·三版）—— **`#1` 路线放弃**，改走 `#0x40`
- 二次实现（server `9afadb9`）实测**仍卡死/崩**；bop 的 `CGameAppClient_Err_*.log` 给出铁证：
  ```
  Read Data Error,570,570,217 / ,1 / ,4 / ,4 / ,2 / ,1     ← 无限重复
  ```
  `cursor == size == 570`（每次读都越界）+ 固定模式 `217,1,4,4,2,1`（= 217B SPlayerContex + 12B）。
- ⇒ **客户端 `#1` 期望的结构**（据 `0x265DB0` 读取序列）：`[4,4 sceneID][1 roomType][1 ?][4 ][4 ][2 itemCount][1 ?]`
  **`[217 SPlayerContex]`**`[1 manorCount]` + manor 条目段 + **玩家记录（217+12B/人）** + 道具段；
  而**服务端实际发送**的是 `[sceneID 8][roomType 1][field10 4][manorCount 1][itemCount 2][compLen 4][comp…]`
  —— **两者从第 3 个字段起就错位**，客户端一路越界读；旧服务端能跑是因为**流尾之外是零填充**，
  某个"计数"读到 0 就终止循环。**任何追加字节**（我们的线格）都会把该计数读成非零 → **循环失控 → 卡死/崩**。
- ⇒ **`#1` 不可安全改**（除非完整复刻上面整段结构；收益/风险不成比例）。**已 revert**（`4e7edbc`）。
- ⇒ **改走 re0hook `#0x40` 独立消息**：客户端侧 C 代码用
  `0x3365C4(scene, oid)` 取玩家 → `0x392B04(manor, player)` 建线 → 逐格 `0x336672(scene, (x|y<<16))` 取单元 →
  `line->vt[+0x14](unit,0)`（或 `0x392CE4`）→ `0x394EDC(player, line)` 挂线；服务端只需在入局/重连时**给本人**发 `#0x40`。
  隔离、不动核心协议 —— 计划见 §2（本条优先级高于 §2.0 捷径，捷径已作废）。

## 0.6 首版踩坑（2026-10-10 深夜，给复现者）—— 两个致命细节
- 首版（server `775345c`）实现 §0.5 后**实测崩/ANR**：客户端 `CGameAppClient_Err_*.log` 出现
  `Read Data Error,476,639,217`（217=SPlayerContex 长度）+ `Position Not Line` + `CCharacter::SetPixelPos NOT IN Scene`。
  → **已 revert**（`307c953`/`180618a`），二次实现 `9afadb9`。两个独立根因：
  1. **`#1` payload 必须 ≤1023 B**：shell 帧 `[u8 sizeHi][u8 sizeLo]` 规定 **`sizeHi≤3`**；首版日志里 `#1` 到 **1028 B**
     → 客户端按错位解析。→ 二次实现给线格加**总预算 140 格**（3B/格，取线尾、多坑公平），并加超限告警日志。
  2. **方向掩码不能为 0**：条目第 2 字节 = 首线段方向掩码 `1=(-1,0) 2=(+1,0) 4=(0,+1) 8=(0,-1)`；
     客户端 `nCells==1` 时在 `0x3891AA` 的位移循环里**找该字节的置位** → 填 0 **死循环 ANR**。
     → 二次实现按 `cells[0]→cells[1]` 实算（单格默认 2）。
- 客户端 `#1` 读取序列（`bl 0x265DB0(dst, n)` 顺序，供核对）：
  `4,4 (u64 sceneID) | 1 | 1 | 4 | 4 | 2 | 1 | 217 (SPlayerContex!) | 1 (条目数)` → 条目循环
  `[2 oid][1 dir][1 b][1 hasLine][2 nCells] + n×(2 (x,y) + 1 val)` → 之后是道具段 `2 | 24 (SItemContext) | 8 | ...`。
  ⚠️ `#1` 里竟然还有一个 217B 的玩家 ctx 读取（客户端会读、旧服务端不喂 → 一贯的 `Read Data Error`，**非致命**）。

## 0.5 ★捷径发现（2026-10-10 深夜）—— `#1` 本来就带"线数据"（**已实现，纯服务端**）
- 扫 `bl` 引用点：**`CPlayerClient::SetCurLine@0x394EDC` 全程序只有一个调用点 `0x389318`**，
  它位于函数 **`0x388C50` = `#1 AnswerJoinRoomSucceed` 的 handler**（正是 `build_c2.py` 在 `0x388C4C` 挂钩"进房成功清缓冲"的那个
  函数 ✓）。
- **条目布局（已逐条确认）**：`[u16 objectID][u8 a][u8 b][u8 hasLine][u16 nCells] + nCells×(u8 x,u8 y,u8 val)`；
  循环 `0x389142`：读 u16 → `GetPlayerByObjectID(0x3365C4)`；读 3 个 u8（a/b/**hasLine**）；读 u16 nCells；
  逐格读 `2B(x=低,y=高) + 1B val` → **首格** `CreateManorLine(0x33DEC4)(…, player, unit)`、**其余格** `line->vtable[+0x14](unit,0)`；
  收尾 `hasLine != 0` → `SetCurLine(player, line)`(`0x394EDC`)。读流用 `bl 0x265DB0(dst,src,n)`。
- **根因（已确认）**：服务端旧 `build_manor_entries()` 把 `TEAM_COLORS[idx]`（非 0）填在 **`hasLine`** 位、nCells=0
  → 客户端对**每个坑位** `SetCurLine(player, NULL)` = **把线清掉** ⇒ "重连/迟到者看不到在画的线" ✓。
- ⇒ **已按"纯服务端"实现**（server `775345c`，`2026-10-10`）：`build_manor_entries(line_cells)` → `hasLine=1` + `sess.trail`
  （3B/格，`val=1` 暂猜）；入局处按 `MATCH.reals` 收集 trail 传入。自测 **case43**（43 例全过）；field 已重启。
- 静态描述符表另发现：`0x3F000` 起每 **16B** `{handler|1, size, const(0xC0012/0xC0022), mangled 名指针}`（按**链接顺序**、非 id 顺序）。

## 1. 客户端侧逆向结论（capstone 复核，文件偏移=VA，arm32 Thumb-2）
| 项 | 结论 |
|---|---|
| `CPlayerClient::SetCurLine` @`0x394EDC` | **只有一条** `str.w r1,[r0,#0x168]` + `bx lr` —— `void(player, line)`，写 player+0x168=当前线 ✓ |
| `CManorClient::CreateManorLine` @`0x392B04` | `r0=this(manor), r1=player`：`new(0x2C)` → ctor `0x392AE0(new, manor+0x18, player)` → 返回线对象 ✓ |
| `CManorLineClient` ctor @`0x392AE0` | 先调基类 ctor `0x33DD00`；**vptr = `*(GOT@0x558650)` + 8**；vtable base = **`0x54A970`**；`+0x24/+0x28` 置 `0xBF800000`(=-1.0f) |
| 线对象 vtable（vptr 指向 +8） | `[+08]=0x392A00`(dtor) `[+0C]=0x392A1C`(deleting dtor) `[+10]=0x33D998` `[+14]=0x33D99C`（取 manor/owner）`[+18]=0x392D04`（大函数/浮点，疑"线消费/固化"）**`[+1C]=0x392CE4`（疑 AddUnit 客户端覆写）** `[+20]=0x33E254` |
| **AddUnit（客户侧）** @`0x392CE4` | `r5=this(线), r4=r1(单元指针), r6=r2(值)`：先 `bl 0x38EEE2(line->+0x14, unit+0xC)`，再**尾调基类 `0x33E38A`**(this, unit, val) ✓ |
| 单元结构 | `unit+0xC = x(u16)`、`unit+0xE = y(u16)`（与领地钩子 `hook_add` 里 `ldrh r0,[r6,#0xC]` 一致 ✓） |
| 派发表 | `GetMsgFunction()@0x3889C4` = 懒初始化单例（返回容器：`+0/+4/+8` = vector begin/end/cap，**元素 20B**）；`RegisterMsgCmd<T>@0x389844` **按 id 稠密注册**且**断言 `size==id`**（见 `cmp r3,#1/#2…` + 报错函数 `0x389704`）→ 新 id 只能在游戏全部注册完后**追加/改写** |

## 2. 实现计划（下一会话照做）
0. ✅ **捷径已实现**（§0.5，server `775345c`）：`#1` manor 条目发 `hasLine=1 + sess.trail` → **待实测**
   （双端：一方画线、另一方入局/重连是否可见）。客户端 `#0x40` handler **降级为兜底**（暂不做）。
1. **先补两条逆向（1~2 条命令/一次真机探针即可）**：
   - **objectID → `CPlayer*`** 的查表（线索：`#2` handler `0x3883A4` 内部；或 director(`CGameAppClient::Inst()+828`)/
     `CGameSceneClient` 的玩家数组按 id 查找）；
   - **派发表调用约定**（dispatcher 怎么调 `OnMsgCommand`、`CheckMsg` 签名）——不确定就**临时 hook `0x3883A4`（`#17` handler）
     打印一次 `r0/r1/r2`**，真机一发 `#17` 就知道。
2. **客户端（re0hook 库内 C）**：
   - 注册：库构造器**延迟到派发表建完**（或 hook `RegisterMsgCmd`）后，把 id `0x40` 表项写入 `{CheckMsg, OnMsgCommand, ?, size, name}`；
     若表项布局/调用约定与猜测不符，按 §1 探针结论修。
   - handler（伪码）：
     ```
     u8 oid=buf[1]; u8 n=buf[2];
     CManor* m = <director->GetManor()>;      // Inst()->+828->+292（与领地钩子同源）
     CPlayer* p = <按 oid 找玩家>;
     CManorLine* line = m->CreateManorLine(p);      // 0x392B04
     for each (x,y in cells) { 构造/复用 unit; line->AddUnit(unit, val); }   // 0x392CE4
     p->SetCurLine(line);                            // 0x394EDC
     ```
     注：`AddUnit` 需要一个"单元指针"（结构含 x@+0xC/y@+0xE）——可**借用领地路径同一个单元对象池/工厂**（`CManor::AddManorUnit` 附近
     `0x33DB70/0x33DC04` 那些函数，逆一下就能拿到"按 (x,y) 取/建 unit"的调用）✓。
3. **协议**：`F2C #0x40` = `[0x40][u8 oid][u8 n][n×(u8 x,u8 y)]`（≤255 格/条，同 oid 多条累加）。
4. **服务端**：`sess.trail / sess.trail_set`（已跟踪，见 `smoke_field7` case39）→ **入局/重连时对该会话**逐玩家发 `#0x40`；
   清线（线被消费/切断 → 撤格）另行设计。
5. **验证顺序**：① 只恢复"**别人**的线"（本人自线先不做 —— A1 的 `#4` 对自身有副作用/ANR 教训）；
   ② logcat 探针（打 oid/n/前几格）；③ 迟到者掐线重进看线回来；④ 再考虑清线与自线。

## 3. 本轮（起手）变更
- 无代码变更；本文 + `Re0_dedicated_client/TODO.md` 线同步条目补逆向结论。
- 环境：三服在跑（version 29436 / world 21164 / field 35000）；MuMu emulator-5558；MT MCP `adb forward 8787`。

## 4. 下次接手顺序
1. §2.1 两条逆向 → §2.2 客户端 handler → §2.3/2.4 服务端下发 → §2.5 验证。
2. 若"清线"困难：先只做"连接后补线"（线只增不减），把"线不该有的格"交给后续（或跟 `#4` 清格路径）。
3. 其它（可并行）：`C2F #5 ExitRoom`、死亡清地同步、重生后本机线（10 §5.4）、托管跑 AI、结算页个人战绩。
