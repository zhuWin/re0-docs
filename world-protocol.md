# World 主服务器协议笔记

来源：`Lua/misc/ShellCommonLua/protocal/*`（协议定义）+ `libShellClient.so` 静态逆向（帧/登录/原生消息）。
适用版本：粉刷匠大作战 v1.3.3（`GetModuleVersion()` 返回 `1.3.3.4.7`）。

---

## 0. 结论速览

* **协议是「Lua 定义包体 + C++ 定义帧」的两层结构**。包体结构（字段顺序/类型）全部在 Lua 里，服务端照着 `Prt*2*.lua` 即可序列化。
* **世界服是明文 TCP**（无加密、无握手密钥）。帧 = `2 字节大端长度 + payload`，payload 首 2 字节为消息 ID（小端）。
* **登录握手不需要帐号密码校验**：客户端随便发 `CValidateClient`，服务端回 `CW2C_ValidateResult` 即进入游戏。这是重实现服务端最省事的一步。
* 存档（`CPlayerDB`，9668 字节）用**标准 zlib**压缩后放进 `ValidateResult`。Python 的 `zlib.compress()` 可直接对接。
* 有 3 个**只在 Native 实现**的世界服消息，不在 Lua 协议表里：`#0 CW2C_ValidateResult`、`#39 CW2C_NotifyMonthChanged`、`#76 CW2C_SyncServerTime`。

---

## 1. 分层结构

```
TCP payload
 └─ Gamma shell 帧（长度头，见 §2）
     └─ u16 小端 msgID
         └─ 包体（= Lua OnPack/OnUnpack，或 C++ CW2C_*/CW2C_* 结构）
```

消息 ID 空间被三段共用（见 `CGameConnToWorldLua:PostShellMsg`）：

| ID 范围 | 协议表 | 说明 |
| --- | --- | --- |
| `0 .. 1999` | World（`g_PrtWorld2ClientClass` / `g_PrtClient2WorldClass`） | 主服务器 |
| `2000 .. 2999` | Rank（`eRank_MinId = 2000`） | 排行榜 |
| `>= 3000` | Social（`eSocial_MinId = 3000`） | 社交 |

World 下发消息的转发规则（C++ 侧 `CGameConnToWorld::OnShellMsg` / `RegisterMsgCmd`）：
* 纯 Lua 消息 → 落到虚函数兜底，转给 Lua `OnNetReply`；
* `#0`、`#39`、`#76` 被 C++ 注册拦截，走原生处理（不走 Lua）。

---

## 2. Gamma shell 帧格式

传输层按**首字节**分派（`Gamma::CPrtConnection::RegisterMsgHandler` @ `0x32a734`）：

| 首字节 | 类型 | 头长 |
| --- | --- | --- |
| `0x00–0xFC` | `CGC_ShellMsg8`（普通） | 2 |
| `0xFD` | `CGC_ShellMsg32`（超长） | 5 |
| `0xFE` | 心跳 `CGC_HeartbeatMsg` | 1 |
| `0xFF` | 心跳回应 `CGC_HeartbeatReply` | 1 |

**普通帧**（payload < `0xFD00`，发送侧 `sub_32A274`）：

```
+0  u8   lenHi        // = payload 长度高字节，同时也被当作“通道号”（0–3 明文）
+1  u8   lenLo
+2  ...  payload      // 长度 = len = lenHi<<8 | lenLo
```

* 长度**只算 payload**（含 u16 msgID），不含 2 字节长度头。
* 通道号 `0–3` = 直连明文；`>= 4` 且启用了 KCP 时走 `ikcp_input`（Field 实时房间用，World 用 0）。
* payload ≥ `0xFD00` 时改用：`0xFD` + `u32 小端长度` + payload（共 5 字节头）。

**心跳**：`CGC_HeartbeatMsg` = 单字节 `0xFE`（`SendHeartBeatMsg` 构造 `v6[0]=0xFE`）；回应 `0xFF`。

> 备注：`Gamma::CPrtConnection::SendHeartBeatMsg` 发送时把 `(this+31)` 清零并记录时间戳，`OnUpdate` 超时判定见 `OnCheckTimeOut`。

---

## 3. 连接与登录时序

```
Client                                 Server
  |  TCP connect  --------------------->|
  |                                     |
  |<---- W2C #68 COnWorldConnect -------|   公告列表（u8 count + 每条 title/content/imgURL/imgMD5）
  |                                     |
  |----- C2W #0  CValidateClient ------>|   账号/token/channel/sdk/pid/gid/设备ID/时间/机型
  |                                     |
  |<---- W2C #0  CW2C_ValidateResult ---|   服务器时间 + accountID + 图片CDN + zlib(CPlayerDB)
  |      （Native，不在Lua表）           |   客户端收到后进入游戏主界面
  |                                     |
  |<---- W2C #76 CW2C_SyncServerTime ---|   周期时间同步
  |<---- W2C #39 CW2C_NotifyMonthChanged|   跨月通知
  |<==== 之后各种 Lua W2C/C2W 消息 =====>|
```

要点：
* `COnWorldConnect` 是**连接建立后服务端主动**下发的第一条消息；客户端在它的 `OnNetReply` 里才调用 `Login()` 发 `CValidateClient`。
* 收到 `CW2C_ValidateResult` 后 Lua 回调 `CGameClient:ValidateResult(Buffer, nBufferLen, nBlockDataHeadSize)`，解出存档并显示主界面（`CGameClient.lua:368`）。
* `#68` 若公告数为 0，客户端直接登录；否则先弹公告窗。

---

## 4. C2W #0 `CValidateClient` 载荷

`PrtShellClient2World.lua:5` 定义 `EXTRA_SIZE`，`OnPack` 依次写入。所有字符串用 `WriteUTFBytes` 后按固定块大小 `SetPosition` 对齐（不足补 0）。

固定头部：

```
+0   u16  msgID = 0
+2   u32  CurVersion.low      // g_App:GetDataVersion():GetLow32()
+6   u32  CurVersion.high
+10  u32  EXTRA_SIZE = 1028    // 常量，等于其后所有字段字节和
```

其后字段（`EXTRA_SIZE` 展开，**偏移相对 +14**）：

| 字段 | 大小 | 常量 |
| --- | --- | --- |
| Account | 96 | `ACCOUNT_BYTE_SIZE` |
| Token | 256 | `LOGIN_TOKEN_SIZE` |
| Channel | 48 | `CHANNEL_BYTE_SIZE` |
| SDKType | 48 | `SDKTYPE_BYTE_SIZE` |
| PID | 16 | `LOGIN_PID_SIZE` |
| GID | 16 | `LOGIN_GID_SIZE` |
| GHomeDeviceID | 64 | `UUID_LEN` |
| PushDeviceID | 64 | `UUID_LEN` |
| Time | 4 | `m_nTime`（秒，来自 `GetNatureTime()/1000`） |
| graphicDesc | 128 | `GRAPHICDESC_LEN` |
| deviceDesc | 64 | `DEVICEDESC_LEN` |
| cpuType | 64 | `CPUTYPE_LEN` |
| osDesc | 64 | `OSDESC_LEN` |
| uuid | 64 | `UUID_LEN` |
| languageCode | 8 | `LANGUAGE_LEN` |
| macLow | 4 | |
| macHigh | 4 | |
| cpuFrequency | 4 | |
| cpuCount | 4 | |
| memSize | 4 | |
| screenX | 2 | |
| screenY | 2 | |

常量值逆向自 `CRegisterShellCommon::RegisterFunction` / `CRegisterEngineCommon::RegisterFunction` 的 `RegistConstant` 调用（`ACCOUNT_BYTE_SIZE=0x60`、`LOGIN_TOKEN_SIZE=0x100`、`GRAPHICDESC_LEN=0x80`、`UUID_LEN/DEVICEDESC_LEN/CPUTYPE_LEN/OSDESC_LEN=0x40`、`LANGUAGE_LEN=8`、`CHANNEL_BYTE_SIZE=SDKTYPE_BYTE_SIZE=0x30`、`LOGIN_PID_SIZE=LOGIN_GID_SIZE=0x10`）。

**服务端解析建议**：帧头 + `u16 id` 后直接跳过 `4+4+4`，再按上表切片；其中真正需要的只有 Account / Channel / SDKType 等展示字段，其余可忽略。

---

## 5. W2C #0 `CW2C_ValidateResult`（Native）

由 `CGameConnToWorld::OnMsgCommand<CW2C_ValidateResult>` @ `0x38aa98` 处理。
`CheckMsg` 要求 payload ≥ 87 字节（固定头 87）。载荷布局：

```
+0   u16  msgID = 0
+2   u16  serverID                       -> CGameAppClient::GetServerID()  (this+674)
+4   u16  flag (==1)                     -> this+44（新角色/首次标记）
+6   u32  unknown6                       -> this+760
+10  i32  zoneTime                       -> SetNatureTime() 第 2 参
+14  u64  serverNatureTime (ms)          -> SetNatureTime() 第 1 参 ★必须放在 +14
+22  u64  curUpdateTime (ms)             -> CTickMgr::SetCurUpdateTime()
+30  u64  accountID                       -> this+752（GetAccountID）
+38  u32  unknown38                       -> this+764
+42  char[32] pictureKey                  -> SetPictureKey()（this+785）
+74  u8   blockDataHeadSize（通常 24）    -> Lua 参数 3
+75  u32  playerDataLen（zlib 字节数）    -> Lua 参数 2
+79  u32  imgCDNLen
+83  u32  trailingFlag/len               // !=0 时处理后置内嵌消息
+87  char[imgCDNLen] imgCDN               -> SetImgCDN()（this+632）
87+imgCDNLen   byte[playerDataLen]  zlib(CPlayerDB 初始块)
87+imgCDNLen+playerDataLen   [可选] 后置内嵌 shell 消息
```

* `playerDataLen` 指向的压缩块结构见 `playerdb-schema.md` §4。
* `pictureKey` 最多 32 字节，以 `\0` 截断。
* 固定头之外的字段 `+6 / +18 / +38 / +83` 语义未完全确认（推测为标志位/上一版本号），**首版服务端填 0 即可**，客户端主要用 serverID / accountID / 时间 / 图片 CDN / 存档块。
* `serverNatureTime` 与 `curUpdateTime` 都是 64 位毫秒时间戳；`SyncServerTime`（§6）会持续校正。
* ⚠️ **`serverNatureTime` 在 `+14`（u64），不是 `+10`**；`+10` 是 i32 `zoneTime`。
  若把 u64 放在 `+10`（早期实现的错误），客户端 `SetNatureTime` 会拿到错值，`#76` 与本地
  `GetNatureTime()` 相差几十亿 ms → 客户端把**游戏时间倍率**顶到上限 20× → **整个游戏快进**
  （动画/移动/倒计时全变快）。这正是"连 World 才加速、离线包不加速"的根因。

---

## 6. 其它 Native W2C 消息

这两个都没有 Lua 定义，必须由服务端按 C++ 结构直接下发。

### #39 `CW2C_NotifyMonthChanged`（`OnMsgCommand` @ `0x38aa18`，size 14）

```
+0  u16 msgID = 39
+2  u32 field2   -> CGameAppClient this+192
+6  u32 field6   -> CGameAppClient this+191
+10 u32 field10  -> CGameAppClient this+193  (置 this+776=1)
```

### #76 `CW2C_SyncServerTime`（`OnMsgCommand` @ `0x38a730`，size 10）

```
+0  u16 msgID = 76
+2  u64 serverTimeMs
```

客户端据 `serverTimeMs - GetNatureTime()` 计算漂移并用 `SetGammaTimeScale` 调整时间流速（钳在 0.8–20×）。**服务端需要周期性下发**以维持客户端时间；首版可在登录后定时发送。

---

## 7. 消息 ID 分配 & 转发

World 的 C++ 分派表长度为 92（ID `0..91`，`RegisterMsgCmd` resize）。其中：

* `#0`  = `CW2C_ValidateResult`（Native）
* `#39` = `CW2C_NotifyMonthChanged`（Native）（Lua 表里 35–39 段被注释，正好空出）
* `#76` = `CW2C_SyncServerTime`（Native）（Lua 表里 76 未用）
* 其余 1–91 → Lua `OnNetReply`

C2W（客户端→服务端）ID 0–81，见 `PrtShellClientWorldID.lua` 的 `g_tblPrtClient2World`；W2C 见 `g_tblPrtWorld2Client`。**完整表以 Lua 文件为准**，本目录不重复粘贴。

---

## 8. 实现建议（最小可登录服务端）

1. TCP 监听 `IP:Port`（`fsj_serverlist.txt` 指定的地址）。
2. 连接建立 → 发 `#68 COnWorldConnect`（`u8 0` 即无公告）。
3. 收 `#0 CValidateClient` → 记录 account/channel → 发 `#0 CW2C_ValidateResult`：
   * 填 serverID=1、accountID（可用固定值）、服务器毫秒时间；
   * `playerDataLen` / `imgCDNLen` / `imgCDN` 按需；
   * 存档块用全 0 的 9668 字节 buffer 取 `[offset+24 .. offset+size)` 逐块拼成 `[u8 blockCount][u8 index][u32 size][data]...`，再 `zlib.compress()`。
4. 之后按需回各种 W2C（例如 `#1 CNotifyPropertyChanged`、`#40 CAnswerQueryPlayerBaseData` 等）。
5. 定期发 `#76 SyncServerTime`。

> 存档全 0 时：`CPlayerBaseData` 的 nickname 为空，客户端可能弹改名；先走通流程即可，后续再补合法存档。

---

## 9. 待确认 / TODO

* `ValidateResult +6 / +18 / +38 / +83` 的确切语义（建议在真实抓包中比对）。
* `COnWorldConnect`（#68）里 `m_tblDeclaration` 的字符串长度字段已确认（u16 title/content/imgURL/imgMD5 size），但**声明列表为空**是否被客户端接受已由 `OnNetReply` 逻辑证实：空列表直接登录。
* Field 服务器（实时对战）走 KCP + 1 字节小包头，另行整理。
