# Field（实时对战）服务器协议笔记

来源：`Lua/misc/ShellCommonLua/protocal/PrtShellClientFieldID.lua`、`PrtShellClient2Field.lua`、
`PrtShellField2Client.lua`，以及 `libShellClient.so`（`CGameConnToField::RegisterMsgCmd` @ `0x389844`）。

状态：**协议已梳理，传输层待实机确认（UDP/KCP）**。

---

## 0. 总览

World 匹配成功后，下发 W2C `#4 CFieldInfo`，客户端据此转连 Field 服务器开始实时对战。
Field 使用**小包头（1 字节消息 ID）**，传输层 `GetBaseConnType=1`（World=0/TCP），
即 **UDP + KCP**（`CPrtConnection` 构造时会 `ikcp_create`）。

```
World ──(#4 CFieldInfo: addr/port/checkKey)──> Client
Client ──UDP(KCP)──> Field
  C2F #9  CheckConnect           -> F2C #18 CheckConnectReply
  C2F #0  QueryJoinRoom(account, checkKey, enableAI, headIcon)
                                  -> native F2C #21 CF2C_AnswerJoinRoomSucceed
  ... 实时同步 ...
```

## 1. W2C #4 `CFieldInfo`（World 下发）

`PrtShellWorld2Client.lua:246`：
```
char[64] m_strFieldAddress   // 固定 64 字节，NUL 填充
u16      m_nFieldPort
u32      keyLow              // ReadUnit64String: 先低32位
u32      keyHigh             // 再高32位
u8       m_nReconnect        // !=0 表示断线重连
```
`checkKey` 是 16 位十六进制字符串（高32位在前），见 `Help.lua` `WriteUnit64String/ReadUnit64String`。
World 下发的 key 必须与 Field 校验的一致。

## 2. Field 消息 ID

### 2.1 C2F（Client → Field，1 字节 ID）
| ID | 名称 | 载荷 |
| --- | --- | --- |
| 0 | `CQueryJoinRoom` | u64 accountID, u32 keyLow, u32 keyHigh, i8 enableAI, i16 headIcon |
| 5 | `CExitRoom` | 空 |
| 7 | `CSendScriptedCmd` | UTF 字符串 |
| 9 | `CCheckConnect` | 空 |
> 另有原生 C2F（移动/技能等，未在 Lua 表内，待逆向）。

### 2.2 F2C（Field → Client，1 字节 ID）
Lua 定义（`g_tblPrtField2Client`）：
| ID | 名称 |
| --- | --- |
| 0 | `AnswerJoinRoomFailed` |
| 10 | `NotifyFieldKick` |
| 16 | `NotifyTeamOut` |
| 18 | `CheckConnectReply` |
| 28 | `NotifyObserverCount` |
| 29 | `NotifyRemovePlayer` |

原生 `CF2C_*`（`CGameConnToField::RegisterMsgCmd` 解出，索引=消息 ID）：
| ID | 名称 | 固定长度 |
| --- | --- | --- |
| 1 | `CF2C_AnswerJoinRoomSucceed` | 21 |
| 2 | `CF2C_NotifyPlayerCreate` | 5 |
| 3 | `CF2C_NotifyPlayerDestroy` | 3 |
| 4 | `CF2C_NotifyPlayerMoveTo` | 7 |
| 5 | `CF2C_NotifyPlayerStop` | 4 |
| 6 | `CF2C_NotifyPositionChanged` | 2 |
| 7 | `CF2C_NotifySetRhythmValue` | 4 |
| 8 | `CF2C_NotifyCreateGolds` | 6 |
| 9 | `CF2C_NotifyCollideDropOut` | 5 |
| 11 | `CF2C_NotifyPlayerData` | 101 |
| 12 | `CF2C_NotifyPlayerState` | 3 |
| 14 | `CF2C_NotifySysScore` | 7 |
| 15 | `CF2C_NotifyPlayerKill` | 8 |
| 17 | `CF2C_NotifyManorCreate` | 18 |
| 19 | `CF2C_UseSkill` | 5 |
| 20 | `CF2C_NotifyCooldownDone` | 3 |
| 21 | `CF2C_NotifyAddPassiveSkill` | 6 |
| 22 | `CF2C_NotifyObservedPlayer` | 9 |
| 23 | `CF2C_NotifyPropertyChange` | 6 |
| 25 | `CF2C_NotifyExpManorCreate` | 5 |
| 26 | `CF2C_NotifyCollideExpUnit` | 4 |
| 27 | `CF2C_NotifyExpFreeCircle` | 3 |
| 30 | `CF2C_NotifyAddEquipPassiveSkill` | 6 |

> 原生与 Lua 共用同一 1 字节 ID 空间，Lua 的 0/10/16/18/28/29 正好落在原生未用的空隙。

## 3. 最小握手流程

1. 客户端连上 Field 后发 `CCheckConnect`（#9）。
2. 服务器回 `CCheckConnectReply`（#18，空）。
3. 客户端 `CCheckConnect:OnNetReply` 发 `CQueryJoinRoom`（#0）。
4. 服务器校验 checkKey，回原生 `CF2C_AnswerJoinRoomSucceed`（#1，21 字节）→ 客户端进入房间。
   * 失败可回 Lua `AnswerJoinRoomFailed`（#0）。
5. 之后服务器持续推送 `CF2C_NotifyPlayerCreate/PlayerData/PositionChanged/...`，
   客户端上报移动/技能等原生 C2F。

## 4. 传输层（待实机确认）

* `TBaseConnAlloc<CGameConnToField>::GetBaseConnType()` = **1**（World = 0）。
* `CPrtConnection` 构造：该值非 0 时创建 `ikcp`（conv 来自 `CConnectionMgr`），
  即 **UDP 上的 KCP**；shell 帧作为 KCP 载荷。
* 两种实现路线：
  1. **在服务端实现 KCP**（Python 有参考实现），与客户端对称握手/ACK/重传。
  2. **客户端打补丁**：把 `TBaseConnAlloc<CGameConnToField>::GetBaseConnType` 改成返回 0，
     则不建 KCP，改走**裸 UDP + shell 帧**，服务端解析大幅简化（UDP 每包=一个 shell 帧）。
* 建议先用路线 2 打通，再决定是否上 KCP。

## 5. 待办

* 确认 KCP 的 conv 来源与握手细节（抓包 `adb shell tcpdump` 或 Wireshark）。
* 逆向原生 C2F（移动/技能/碰撞）与 `CF2C_PlayerData` 的结构。
* 房间/结算：`cf2c` 消息与 World 的 `#5 CTeamResult`/`cnotifybalancefinished` 的衔接。

---

## 6. 实机验证补充（2026-10-03）

### 6.1 传输层（已确认并实现）

* UDP 数据报 = **2 字节传输头 + KCP 段**。
* 传输头：`[u8 = (kcpLen>>8) + 4][u8 = kcpLen & 0xFF]`（`sub_32A1E0` 的封装）。
  首字节 `>=4` 即 KCP 通道（与 `OnNetMsg<CGC_ShellMsg8>` 的 `(v11-4)<<8` 解码对应）。
* KCP 段为标准 `ikcp`（24 字节头）。KCP 载荷 = `[BE16 总长][若干 shell 消息]`；
  **首个 KCP 载荷会带一个心跳字节 `0xFE` 前缀**，解析时先跳过。
* 实现：`server/kcp.py`（ikcp 精简移植）+ `server/field_server.py`（UDP + 2 字节头 + KCP）。

### 6.2 握手实测成功

```
C2F #9 CheckConnect                      -> F2C #18 CheckConnectReply
C2F #0 QueryJoinRoom(account, key, ...)  -> native F2C #1 CF2C_AnswerJoinRoomSucceed
```
实测日志：
```
new session conv=d14d4926
C2F #9 CheckConnect
C2F #0 QueryJoinRoom account=1000000001 key=0000000000000001
-> F2C #1 AnswerJoinRoomSucceed
```

### 6.3 `CF2C_AnswerJoinRoomSucceed`（21 字节头 + 变长数据）

`CGameConnToField::OnMsgCommand<CF2C_AnswerJoinRoomSucceed>`（`0x388c4c`，`CheckMsg` 固定 21）：
```
+0  u8  msgID = 1
+1  u64 sceneID            ← 传给 CGameAppClient::SwitchGame(sceneID, roomType, musicID)
+9  u8  roomType           ← ★ 决定玩法（eRT_Endless=0 / LimitTime=1 / Team=2 …）
+10 u32 (存到 场景+712)
+14 u8  manorCount
+15 u16 itemCount
+17 u32 manorDataLen（压缩后长度）
+21 ... manorData[manorDataLen]（RLE 压缩的地块网格）
     + manorCount 组地块条目 + itemCount×道具条目
```
> 逆向确认：`vptr+0xB4` = `SwitchGame`，参数顺序为 `(this, sceneID(u64), roomType(u8), musicID)`，
> 其中 `musicID` 取客户端当前选择（不走本包）。**之前把 `+9` 当标志位填 0 → 玩法变成自嗨；
> 正确应填 roomType（团队=2）。** `+5` 只是 sceneID 的高 32 位。

### 6.4 进图成功（空地块）

用 `server/responses.py` 的 `build_answer_join_room_succeed` + `rle_encode`：
* 21 字节头：`scene_id=1, map_field=1, flag=0, field10=0, manor_count=0, item_count=0`；
* 地块 `manor_grid` 用 **120×120 全 `0xFF`（空）**，RLE 后 228 字节；
* 总消息 249 字节，经 `[BE16 len]` + KCP 下发。

实测客户端日志：
```
TraceEnterRoom---------CF2C_AnswerJoinRoomSucceed( 249 ) : 4294967297
CF2C_AnswerJoinRoomSucceed Buffer Data Loaded
```
**成功进入地图**（此前回全 0 数据会崩溃）。

* 地图区域表（`assets/config/map/*.r` → utf-16 TSV）：
  `nMapID nAreaID nAreaTpye nAreaParam nX1 nY1 nX2 nY2 nModID nX3 nY3 nTongxing nQuandi`，
  每图 5 个区域，坐标 0–120，`nModID` 指向模块表（模型路径）。
* 团队房 `scene_list.xml`：`nRoomType=2`，`nManorWidth=160`，地图 1/2/3。
* 待办：进图后需继续发 `CF2C_NotifyPlayerCreate` / `CF2C_NotifyPlayerData`，并处理客户端
  移动/技能等原生 C2F，维持 KCP 心跳；地块应从地图区域表生成而非全空。

### 6.5 `CF2C_NotifyPlayerCreate`（222 字节 = 5 头 + 217 `SPlayerContex`）

`CheckMsg` 返回 5。`CGameSceneClient` vtable+248 = `CGameScene::AddPlayer(id, SPlayerContex*, pos, a5)`。
头：
```
+0 u8 msgID=2, +1 u8 objectID, +2 u8 type(→CPlayer::SetPlayerState),
+3 u8 posX, +4 u8 posY, +5..221 SPlayerContex(217)
```
`SPlayerContex` 布局 —— **权威来源是客户端 `ShellCommonLua/scene/CGameScene.lua:CGameScene:CreatePlayerContex`**，
与 native `AddRandomAI` / `CPlayer::OnObjectCreated` / `CGameScene::GetPlayerByAccountID` 完全一致：
```
+0    u64   accountID      ★GetPlayerByAccountID 用它匹配；AI 为 0
+8    i32   manorID（队伍）
+12   i16   headID（头像）
+14   i16   equipID（皮肤，OnEquipUpdated 决定身体外观）
+16   i16   musicID
+18   i16   skillID（主动技能）
+20   u8[150] battleFaceID[]（出生/击杀/死亡表情，nKind 1/2/3）
+170  i32   starNum
+174  u8    skillMaxLevel（主动技能等级）
+175  i16[5] passiveSkillID[]
+185  u8[5]  passiveSkillTopLevel[]
+190  i32   matchTime
+194  u8    equipPassiveSkillTopLevel
+195  char[22] 名字（CHARNAME_BYTE_SIZE=21 + NUL）
```
实测（`OnObjectCreated` 回显）：`CF2C_NotifyPlayerCreate : 1 : ` + ` OnObjectCreated : 1,Painter`。

### 6.5b ★`CF2C_NotifyPlayerData`（原生 #11，101 字节）—— 进入“可玩”状态的关键
逆自 handler `0x38a298`：
```
GetCharacterByID(a2[1]) → CGameAppClient::SetDirector(player)（vtable+176）
→ CPlayerClient::StartUp(equip)（置 player+372=1，开启移动上报）
→ DisableSendMsg(false) → 22 个 Simple32 属性 → InitSkillButton
```
字段：
```
+0  u8   msgID=11
+1  u8   objectID
+2  u16  equipID（StartUp 参数）
+4  u32  echo（handler 会回 5 字节 ack：[1][echo]）
+8  u8   flag（写到 render+36）
+9  u32  skill（InitSkillButton）
+13 u32[22] Simple32 属性
```
**对哪个 player 发，镜头/主控就切到谁**（`SetDirector` 无条件调用）。所以本机只发自己这条。
不发 → 没有 director：镜头不跟随（角色看着像“没生成”）、方向键/技能不显示、也**不会上报移动**。

### 6.5c `CF2C_NotifyObservedPlayer`（原生 #22，9 字节）—— 这是“观战”
`+0 u8 msgID=22, +1 u64 accountID`。handler 除 `SetObservedPlayerID` 外还会调
`CGameMain::SetObserveGame(true)`，**打开观战 UI（隐藏方向键/技能，显示“退出观战”）**。
所以不要对本机玩家发这条；它是给别人观战用的。

数据来源：World 在登录/改技能时把 `build_field_contex(save, accountID)`（217B）写到
`saves/<accountID>.ctx`，Field 进房时读它构造 `NotifyPlayerCreate`。

进房顺序（实测可玩）：`#1 AnswerJoinRoomSucceed` → `#2 NotifyPlayerCreate`（本机 + 所有其他玩家）
→ `#11 NotifyPlayerData`（仅本机）。

### 6.6 客户端移动上报（原生 C2F #2，15 字节）

`CPlayerClient::SendMoveToMsg`（`0x394714`）→ `CGameConnToField::SendShellMsg(buf, 0xF)`：
```
+0  u8  = 2（C2F 消息 ID）
+1  u16 = (int)this+32   （float→u16）
+3  u16 = (int)this+36
+5  u16 = (int)this+40
+7  u16 = (int)this+44
+9  u16 = this+56
+11 u32 = this+64
```
当 `this+56 != 0` 且非自己控制的玩家不发送；`OnMoveTo` 只对本机玩家调用。

### 6.7 广播移动给其他人：`CF2C_NotifyPlayerMoveTo`（7 字节）

`+0 u8=4, +1 u8 = (id & 0x3F) | (flags<<6), +2..+4 压缩坐标, +5 u8 = fromX>>4, +6 u8 = fromY>>4`。
`flags=0` 时客户端解码：
```
from = ((fromX>>4)<<4)+8 , (fromY>>4)<<4 | (a2[3]&0xF)
to   = FormatPixelToLogicCenter( ((fromX>>4)<<4), ((fromY>>4)<<4) + 16*a2[2] )
speed= (16*a2[4]) | (a2[3]>>4)
```
反编码见 `responses.build_notify_player_move_to`。
`CF2C_NotifyPlayerStop`（4 字节）：`+0=5, +1 id, +2 pixelX, +3 pixelY`。

### 6.8 掉落物：`CF2C_NotifyCreateGolds`（原生 #8）

```
+0 u8  msgID=8
+1 i16 baseX
+3 i16 baseY
+5 u8  count
+6 count × u16 objID      ← ★对象ID（服务端指定），不是模型ID！
+6+2*count  count × (i16 x, i16 y)
```
handler（`0x38860c`，**反编译证实**：`DropOut(scene, &pos, count, ids=载荷+6, positions=其后)`）→
`CGameScene::DropOut(pos, count, ids, positions)`（vtable+240 = 基类；**客户端未覆写 → 服务器模式可用**）：
对每对 `(objID, pos)` 调 `CreateItem(objID, basePos, ctx)` 创建 `CItem`，再 `MoveTo` 飞到目标格。
- ★`objID` = **对象ID**：`CreateItem(u16)` 的 u16 即注册到场景的对象ID（`GetCharacterByID` 按它查找；
  `#9/#26` 均以该 ID 寻址）。经验水晶（`#25`）的 objectID 同理由服务端指定 → 两者别撞区段。
- ★**外观（模型）不由本消息决定**：`DropOut` 内部按 `GetRoomType()` 选 `SItemContext[0]`
  = **15（团队房）** / `0（通房）`。团队房下 #8 掉落物 = **经验盒（jingyanhezi）外观**——"原版怪癖"，不是金币。
- 死亡掉落数量（原生）：`CPlayer::KilledByPlayer` → `DropOut(pos, level, extra)`，
  `count = clamp(rand(dropitemmin[level], dropitemmax[level]) + extra, ≤30)`（`explevel.txt`）。

> ⚠️ 客户端本地掉落（`CGameSceneClient::DropOut`，vtable+236）在服务器模式被跳过
> （`if (IsServer()) return;`，`0x38fe1e`）→ 掉落必须由服务端发 `#8`。

### 6.9 客户端 Lua 也可通过 `.r` 打补丁（外围场景）
`CreateMapItem(mapID)` 只在自嗨模式被 Lua 调用；服务器模式下可由客户端 Lua 补调，
见 `peripheral-scene-fix.md`。服务端暂无对应的"生成外围场景"消息。

### 6.10 拾取链路：`CF2C_NotifyCollideDropOut`（#9）（2026-10-08 逆向）
服务端发 `#9 [9][u16 playerObjID][u16 itemObjID]` → 客户端 handler（`0x38a4a4`）：
按 ID 取 player/item → `AddFlyEffect(player, item世界坐标)` → `CPlayer::OnCollideDropOut(player, item)`
→（虚表 +100）`CPlayerClient::PickUpCoin(roomType, 1)` → `AddSimple32Property(eSPT32_PickUpCoin=0, +1)`
（虚表 +204）+ HUD 刷新；随后 `SetState(item, 3)` 销毁。
**计数/除物只由 #9 驱动**：本地 `OnCircle`（服务器模式补丁）只 `SetState(3)`，不涨 PickUpCoin。
若物件已被本地吸附销毁，晚到的 #9 会找不到物件而不计数 → 服务端拾取时另发 `#23 prop0=总数` 兜底。

---

## 7. 方案C：客户端领地上报（C2F #12）+ 心跳 / 重连参数（2026-10-06 增补）

- **C2F #12 = 领地块增量上报**（客户端 `.so` 钩 `CManor::OnAddUnit`/`OnRemoveUnit` 产生）：
  `[12][u8 n][n×(u8 x, u8 y, u8 op)]`，op：`1`=进领地 / `2`=出领地；x/y 为**格**坐标（0..119）。
  服务端 `TERRITORY` **完全以此为准**（方案C；`#2/#3/#4` 自算不再写 TERRITORY）。
  发送节奏：场景 tick 每帧 ≤3 批、连接 tick(1Hz) ≤4 批、Lua 协议消息发送前**全量排空**、进房清空缓冲；每批 ≤255 格。
- **心跳（连接层）**：1 字节 `0xFE` → 回 1 字节 `0xFF`；约每 2 秒一次（仅空闲时发）。
  客户端的 "ping" = **未应答心跳的等待时长**；超过 `config/constant.txt` 的 `FieldReconnectTime`（原 3000ms）即判掉线重连
  （当前客户端已放宽为 20000ms，见 `Re0_dedicated_client/CHANGELOG.md`）。
- **连接层分派**（`libShellClient` `0x32a734`）：KCP 消息首字节 `0..252` = shell 帧
  （`[u8 sizeHi][u8 sizeLo][payload]`，**sizeHi ≤ 3** 才当普通帧；≥4 会被当 KCP 数据）；`253`=ShellMsg32；`254`=HeartbeatMsg；`255`=HeartbeatReply。
- 服务器端 KCP 修复记录（`_parse_una` 过滤条件反转 = 掉线总根源、ACK 乒乓、`snd_una` 不推进）见
  `Re0_dedicated_server/changelog.md` 2026-10-06；回归测试 `server/kcp_stress.py`（0~30% 丢包全过）。

---

## 8. 多端与死亡同步补充（2026-10-08，第 6 轮）

### 8.1 传输层：会话必须按 (conv, addr) 索引
- 两个客户端实例的 **KCP conv 相同**（实测 `d14d4926`，房间级/固定值）；NAT 下服务端看到的源 IP 都是 `127.0.0.1`，
  仅**端口**不同。`SESSIONS` 必须按 **`(conv, addr)`** 索引，否则第二台的数据落进第一台会话、`addr` 被改写
  → 回包发错端口 → **双双重连**（现场：`una` 卡死、`sndbuf` 一路涨）。重连（新端口=新会话）按账号复用坑位；空闲 30s 回收。

### 8.2 `#3 CF2C_NotifyPlayerDestroy` = `[3][u8 id][u8 killerID]`
- `killerID != 0`：`KilledByPlayer + CPlayer::Die`（**有死亡动画**）；`killer=0xFF`（查不到角色）也走此分支（无归属）。
- `killerID == 0`：`DestroyPlayer + CManor::RemovePlayer`（**清轨迹线**、无动画）。
- 真人死亡：受害方 `@SELFOUT` → 服务端向其他人发 `#3(oid, 0xFF)`；重生再 `#2` 重建（**先销毁再重建**，同 oid 重复创建会崩溃）。

### 8.3 `#4 CF2C_NotifyPlayerMoveTo`（7 字节）方向位
- byte1 高 2 位：`0x00=下(+y)` / `0x40=右(+x)` / `0x80=上(-y)` / `0xC0=左(-x)`；`b2=格数`（负向用 `4095*b2`，
  `16*4095 ≡ -16 (mod 2^16)`）；`from` 按轴向 `+8` 中心；`speed = b4*16 + (b3>>4)`（取客户端 `C2F#2` 的 `this+56`）。
- **一次按轴向整段发**；逐格发 + speed=0 会让对方"瞬移到边缘"。

### 8.4 `#14 NotifySysScore` 条目 = **每名玩家一条**；`director_id` = **本人 objectID**（★第 7 轮修正）
- 客户端 `CWndMainRank2:UpdateRank`（团战）：条目 `objectID` 先经 `GetPlayerInfo` 取 `manorID` → 按队分组求和，
  **队伍分 = 队员分之和**；"我的积分" = 条目中 `objectID == directorID` 那条的分数。
- 旧记录"director_id=队伍ID"是第 6 轮临时凑合（只能让"我的积分"显示队分）；正确做法=每人发一条 + 传本人 objectID。
- （传陌生人 objectID 时"我的积分"会显示哨兵 `99999999`，见第 6 轮踩坑。）

### 8.5 计分/归属现状
- 击杀分/连击分是**每会话各自**的；服务端用 `MATCH.ai_dead_until` **只认第一次 `@ENEMYOUT` 上报**去重
  （多客户端都会本地杀 AI）。**击杀归属（killer）**仍待做（客户端 `OnDie` 已带 `Killer` 参数，下一步随 overlay 改造上报）。
- **成员级计分（第 7 轮起）**：初始领地按队内成员**棋盘平摊**（13×13=169 → 85/84）；新领地归 `C2F #12` 上报者
  （`MATCH.territory_owner`，格→成员 oid）；成员分 = 自己的领地格(×Magic 加成) + 击杀分 + 连击分；队分 = 成员分之和。

### 8.6 结算（W2C #27 `CNotifyBalanceFinished`）名次与类型（★第 7 轮核实）
- `teamRank` / `playerRank` 服务端传 **0 基**；客户端解包 `+1`（`PrtShellWorld2Client.lua:432`）后直接用。
- `playerRank` = 本机在**本队成员数组**内的序号（0/1）；写死 0 → 高亮永远落在第一格（"都在一个位置上"）。
- 结算类型：`0=时间到` / `1=圈完全部领地` / `2=其他人都死亡` / `3=提前结算`（`CommonConstDefine.lua`）。
- 团队窗口 `CWndSettTeam`：成员列表=本队数组（两人）；高亮 `i == playerRank`（+1 后 1 基）；队分=成员 `m_nAllScore` 之和。
- 连击分实时 HUD：`#23 prop18 = eSPT32_ComboScore`（属性号表：0=PickUpCoin/1=KillCount/5=MaxComboCount/6=Exp/7=Level/
  13=MaxAreaScore/16=KillScore/17=AreaScore/18=ComboScore）。
