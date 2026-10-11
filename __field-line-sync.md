# 轨迹线同步（RE0 `#24 LineSync`）—— 2026-10-11 设计与实测

> 目标：**断线重连/迟到者看不到别人"正在画的线"**（自线也可能画不出）。
> 路线：**客户端 re0hook 自定义消息 + C handler**（服务端只负责把线格摊平下发）。
> 关联提交：server `363837b`（下发）、client `78d31bc`（re0hook handler）。

---

## 1. 结论先行：为什么不能走 `#1`（本次把旧结论推翻了）

IDA 复核 `CGameConnToField::OnMsgCommand<CF2C_AnswerJoinRoomSucceed>`（`0x388C4C`，全函数反编译）后确认：

`#1` 载荷（`manor` 段）**每条 = 7 字节起的变长结构**：
```
[u32 manorID][u8 color][u8 nPlayers][u8 nLines]
  nPlayers × { u8 oid; u32; u32; u16; u8; 217B SPlayerContex }   ← 服务端从不发（=0）
  nLines  × { u16 objectID; u8 startDir; u8 endDir; u8 setCur; u16 nCells;
              nCells × (u16 packedCell(x|y<<8), u8 valuation) }   ← ★"线记录"
```
- 客户端对**每条**新建 manor 后，会按**条目序号**从 RLE 网格挑格建 unit（`manor->vt[28]`），
  然后读 `nPlayers`、`nLines`；**线记录**才是我要的"轨迹线"。
- 关键：线记录里 `GetCharacterByID(objectID)` 取玩家 → **玩家必须已存在**。而服务端流程是
  **`#1` 先、`#2` 后**（玩家由 `#2 NotifyPlayerCreate` 建）→ **`#1` 里带线记录时玩家还是 NULL**，
  会给 `SetCurLine(NULL玩家)` / `CreateLineFromCrossPos(manor,NULL,…)` → 崩。
  ⇒ 想在 `#1` 里带线，就必须把**玩家记录段（含 217B ctx）**也塞进 `#1`：6 人 × 229B ≈ 1.4KB，
  **超过 shell 帧上限 1023B**，且会与随后 `#2` 的"同 oid 重复建人"冲突（实测会崩）。
- ⇒ **旧记录"`#1` 条目是 `[u16 oid][u8 a][u8 b][u8 hasLine][u16 nCells]`"是错的**，据此做的
  `775345c`（往 `#1` 追加线格）必然把字段全部错位 → 客户端读崩，已 revert。

**顺带确认的两个坑**（都是硬事实）：
- `CManorNode::GetLast()` **空链返回 NULL**；`CManorLine::AddUnit(unit, peer=NULL)` 在**空线**上会
  `*(WORD*)(NULL+14)` → **读 0x0E 崩**。所以"线的第一格"**必须**给 peer（客户端给的是"上一步所在的格"）。
- `#4 NotifyPlayerMoveTo` 的 handler **只调 `CCharacter::MoveTo`，完全不含线逻辑** → A1/A1'（用 `#4`
  回放轨迹）不可能重建远程线；远程线只能靠 `#1` 的线记录或**我们自己造的消息**。

## 2. 设计：`#24 LineSync`（F2C，仅发给入局/重连者本人）

### 2.1 消息
```
u8  msgID = 24
u8  nLines
nLines × {
    u8  objectID            // 真人玩家对象ID（1..6）
    u8  nCells              // 轨迹格数（服务端保证 >= 2，见 §1 的 NULL 崩溃）
    nCells × (u8 x, u8 y)   // 轨迹格（0..119），**按行走顺序**（离旗端 → 当前端）
}
```
服务端 `collect_line_sync()`：只收**在场真人**、`sess.trail >= 2` 格、单线 ≤240 格（取最近 240）、
整包 ≤900B（shell 帧 1023B 留余量）。

### 2.2 客户端（re0hook，C）
派发表 = `Gamma::TDispatch<CGameConnToField,u8>::_instance`（vector，**20B/项、索引=消息 id**），
符号地址 **`0x600D2C`**（`{begin,end,cap}` 三 dword）。原生注册到 id 30（`resize(31)`），
**id 24 槽位从未被写**（原生没注册、Lua 也没用 24）→ **原地填槽**（不 `push_back`，不 realloc，
避开与派发线程的竞态）。槽位布局：`+0 CheckMsg +4 OnMsgCommand +8 0 +12 定长/最小长 +16 name`。

handler 逻辑（地址均为父库偏移）：
```
scene  = *(CGameAppClient::Inst()@0x385940 + 824)          // 与 #4 handler 同口径
player = CGameScene::GetCharacterByID(scene, oid)          // 0x3365C4
manor  = *(player + 292)                                   // 0 = 未绑旗 → 跳过（不崩）
u0 = CGameScene::GetLineUnit(scene, cell0)                 // 0x336672（TVector2<short>，x 低字节/y 高字节）
u1 = CGameScene::GetLineUnit(scene, cell1)                 //   首格必须有 peer → 用第二格
line = CManor::CreateLineFromCrossPos(manor, player, u1, u0)   // 0x33DEC4（= 建线 + 挂首格）
for i in 1..n-1:  CManorLineClient::AddUnit(line, ui, 0)   // 0x392CE4（含 InvalideManorEntity → 刷渲染）
                  CManorUnit::SetValuation(ui, 3)          // 0x33DC04（IDA：线=3）
CPlayerClient::SetCurLine(player, line)                    // 0x394EDC（挂到 player+360）
```
> `GetLineUnit/GetManorUnit` = 场景里**每格预分配的两张 unit 表**（`scene[173]`/`scene[174]`，24B/格，
> `+4` 存 unit 指针）→ **线格不必先出现在 `#1` 网格里**，这一点让整个改动小了一大截。

## 3. 实测（2026-10-11 13:47）
设备装载新包后 `adb logcat -s re0hook`：
```
re0hook : loaded pid=27940 parent=0x50e8000
re0hook : guard installed: tramp=0x5619110 counters=0x57bf000/0x57bf004
re0hook : line-sync installed: slot=24 count=31        ← ★槽位装好（表长 31 = id 0..30，验证预测）
```
→ 客户端侧"填槽 + handler 可被派发"已**真机验证**；剩下的只有**端到端行为测试**（见 §5）。

## 4. 已知风险 / 待验证
1. **首格 peer 语义**：客户端原本给的是"离开旗时上一步的格"（`CPlayer::LeaveManor(prev,new)`），
   我们给的是**线内第二格**（自洽、必然非空）。若观感异常（线头多一小段/接错），改发"朝旗方向的格"。
2. `valuation=3` 取自服务器既有注释（"线=3"）；若线**不显示**但 `SetValuation` 生效，
   可试 0/1/2（`CManor::OnAddUnit` 只对 `<=3` 计分）。
3. 只做了"**补线**"（入局/重连一次性）；**清线**（线被消费/切断）未做。
4. 服务端只在 join 末尾发一次；若重连仍缺线，考虑再加"定期/事件重发"。
5. 帧上限：单包 ≤1023B（本项目 `sizeHi<=3`）；线长超预算时按"最近 N 格"截断（日志有记录）。

## 5. 测试步骤（复测用）
1. 两端进场（限时赛最快）：A 先跑出一条**明显**的轨迹线并**停在半路**（别闭合）；
2. B **掐线重连**（或让 B 后进/迟到）→ **B 应能立刻看到 A 那条线**；
3. 看 Field 日志应有 `-> F2C #24 LineSync lines=[(oid, n)]`；`adb logcat -s re0hook` 看
   `line-sync: applied=1 skip=0`；差一点：`skip>0` 说明 `#2` 未到/旗未绑（时序问题，需把 `#24` 再往后放）。
4. bili 包需同样封包（本次只做了 bop 包 `re0_1.3.3_hook_line24.apk`）。
