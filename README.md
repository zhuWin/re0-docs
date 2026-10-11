# Re0_dedicated 逆向笔记索引

粉刷匠大作战 v1.3.3（Gamma 引擎，ARM32）服务端重实现的逆向资料。

部分文档可能会过时，我会尽量维护，但很多时候事与愿违

**现追增专题目录，部分比较难啃的难关与坑点可以在additional-research呈现**

| 文档 | 内容 |
| --- | --- |
| [world-protocol.md](world-protocol.md) | World 主服务器协议：Gamma shell 帧格式、连接/登录时序、`CValidateClient`、原生 `CW2C_ValidateResult` / `SyncServerTime` / `NotifyMonthChanged`、消息 ID 分配 |
| [playerdb-schema.md](playerdb-schema.md) | `CPlayerDB` 存档块格式（9668B / 18 blocks / 字段偏移）、zlib 压缩、初始全量同步与增量同步格式 |
| [version-check-and-update.md](version-check-and-update.md) | 版本检测流程、远程 `version.inf` 必需键、**APK（AndroidCode）下发与校验**、ServerList 优先级 |
| [client-repack.md](client-repack.md) | 用 MT MCP 改包：`directory.xml` 的 DataPath + `client_config.xml` 的 ServerList，同包名重签名 |
| [field-protocol.md](field-protocol.md) | Field 实时对战服务器：`#4 CFieldInfo`、1 字节小包头消息表、UDP/KCP 传输 |
| [network-setup.md](network-setup.md) | 联机网络定档：模拟器 **NAT**、宿主固定 `10.0.2.2`、adb/MT MCP；为何不能用 Host-Only |

## 关键坐标（`libShellClient.so`）

| 地址 | 符号 | 说明 |
| --- | --- | --- |
| `0x32a734` | `Gamma::CPrtConnection::RegisterMsgHandler` | shell 帧首字节分派（0–252 普通 / 0xFD 超长 / 心跳） |
| `0x32a274` | `sub_32A274` | shell 帧发送组包（2 字节大端长度 / 0xFD + u32） |
| `0x38afcc` | `CGameConnToWorld::OnShellMsg` | World 消息分派（u16 id） |
| `0x38b15c` | `CGameConnToWorld::RegisterMsgCmd` | 注册原生 `#0/#39/#76` |
| `0x38aa98` | `OnMsgCommand<CW2C_ValidateResult>` | 登录结果处理 |
| `0x327438` / `0x327308` | `CLuaBuffer::Compress` / `Uncompress` | **标准 zlib** |
| `0x382db0` | `CAppUpdateMgr::Init` | 版本检测初始化 |
| `0x38370c` | `CAppUpdateMgr::OnNewCodeVersionRetrieved` | 解析远程 version.inf |
| `0x3822d8` | `CAppUpdateMgr::CheckNative` | APK（ZIP+CRC）校验 |
| `0x382460` | `CAppUpdateMgr::Reboot` | JNI `rebootByUpdated(path)` 安装 APK |
| `0x3c64d8` | `CAndroidSDKInterface::GetNativeName` | 固定返回 `GameClient.apk` |
