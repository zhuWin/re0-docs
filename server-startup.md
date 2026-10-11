# 服务端启动方式（重新实现的粉刷匠大作战的服务端）

工作目录（**必须在此目录下运行**，模块是 `server.*`）：

```
D:\粉刷匠大作战\2608新的逆向计划！\V3-1.3.3\Re0_dedicated\Re0_dedicated_server
```

> **网络（2026-10-08 起改用 NAT）：** 模拟器跑 NAT，宿主在模拟器里**固定为 `10.0.2.2`**，换任何物理 Wi-Fi/热点都不变。
> 下面的 `<HOST>` 直接用 **`10.0.2.2`**（不要再查 WLAN）；设备 adb = `127.0.0.1:16448`（实例 2）。
> 详见 [`network-setup.md`](network-setup.md)。

## 1. 三个进程（各自一个终端；**日志已内置**，无需 shell 重定向）

> `<PY>` = 带 Private 防火墙放行的解释器，如 `& 'D:\ai\svc-fusion\project\.conda\python.exe'`（见 §6）。
> 在**本仓库根目录**执行；`logs/` 已在 `.gitignore` 内。

```powershell
# 版本服（HTTP，客户端版本检查 / serverlist）
& <PY> -u -m server.version_server --host 0.0.0.0 --port 18080 --public-host <HOST> --world-host <HOST> --world-port 15062 --data-version 1.3.3.4.7

# 世界服（TCP，大厅/存档/队伍/排行榜）
& <PY> -u -m server.world_server --host 0.0.0.0 --port 15062 --field-host <HOST> --field-port 15063 --field-key 0000000000000001

# 实时对战服（UDP + KCP）
& <PY> -u -m server.field_server --host 0.0.0.0 --port 15063 --log INFO
```

> **日志（2026-10-09 起，内置）**：三服启动时**自建** `logs/<类型>/<类型>_yyyyMMdd_HHmmss.log`
> （`python -u` 无缓冲 + 每条日志即时 flush，崩溃不丢）；启动日志首行会打印 `日志文件: <路径>`。
> 可用 `--log-file <路径>` 指定文件、`--log-dir <目录>` 指定目录（仍用默认文件名）、`--log LEVEL` 调级别。

端口：version `18080/tcp`、World `15062/tcp`、Field `15063/udp`。

> 参数都可用 `--host/--port/--field-*` 覆盖；`--field-host` 必须是对客户端可达的地址
> （World 的 `#4 CFieldInfo` 会把 Field 地址下发给客户端）。
>
> **Field 额外开关（2026-10-09）**：`--team-split`（或 `RE0_TEAM_SPLIT=1`）→ 真人不分同队而是**一人一队**
> （两人 = A1 vs B1），**用于测真人互杀**；默认关闭 = 两人同队（A1/A2）。

## 2. 客户端（改包 APK）

- 包名保持 `com.shandagames.bop`；改动只有 `assets/etc/directory.xml` 的 `<DataPath>` 指向版本服：
  `http://<HOST>:18080/fenshuajiang/versioninfs/`
- 工作 APK：设备 `/storage/emulated/0/MT2/mcp/bop-nobreakpad.apk`
- 安装（同签名覆盖、保留数据）：
  ```powershell
  adb -s <SERIAL> install -r -g <apk>
  ```

## 3. 快速自检

```powershell
Test-NetConnection 127.0.0.1 -Port 15062            # World
(Get-NetUDPEndpoint -LocalPort 15063).OwningProcess # Field
```

日志：`Re0_dedicated_server\logs\<server>\<server>_yyyyMMdd_HHmmss.log`（**服务端启动时自建**，2026-10-09 起）；
`python -u` 无缓冲 + 每条即时 flush，崩溃不丢。历史日志曾在 `_agent-sandbox-network\`（已弃用该位置）。

## 4. 存档 / 关键文件

- 玩家存档：`Re0_dedicated_server\saves\<账号>.bin`（World 落盘，重启不丢）
- Field 用的角色快照：`saves\<accountID>.ctx`（217B `SPlayerContex`，World 登录/改技能时写）
- 配置解包：`_agent-sandbox\gx_dump\`

## 6. 常见坑：Windows 防火墙（设备连不上服务）

现象：设备能 `ping` 通主机，但 TCP 到 `18080/15062` 超时、版本检查报"网络连接失败"。

原因：`C:\msys64\ucrt64\bin\python.exe` 的防火墙放行规则**只有 Public 档**，而 WLAN 是 **Private** → 入站被挡。

规避（无需管理员）：**用一个带 Private 放行规则的 python 解释器来起服务**，例如：

```powershell
& 'D:\ai\svc-fusion\project\.conda\python.exe' -m server.world_server ...
```

（`D:\ai\svc-fusion\project\.conda\python.exe` 与 `D:\ai\gpt-sovits-v2pro-20250604-nvidia50\runtime\python.exe`
在防火墙里都有 Private+Public 的 Allow 规则；服务只用标准库，换解释器无影响。）

或者：以管理员身份给 msys64 python 加 Private 放行，或把 WLAN 网络类别改成 Public。

自检：设备上
```powershell
adb -s <SERIAL> shell "curl -s -m 5 -o /dev/null -w 'HTTP %{http_code}\n' http://<HOST>:18080/"
```

## 7. 时间同步（重要）

登录包 `ValidateResult` 的 `serverNatureTime` **必须放在 `+14`（u64）**，`+10` 是 i32 `zoneTime`。
写错会让客户端 `SetNatureTime` 拿到垃圾值，`#76 SyncServerTime` 与本地时间差几十亿 ms
→ 客户端把游戏时间倍率顶到 20×，**整个游戏快进**。详见 `world-protocol.md §5`。

## 5. 协议文档

- `docs/world-protocol.md`（World TCP）
- `docs/field-protocol.md`（Field UDP+KCP，**含进图/玩家/移动/领地/排行榜；已补 C2F #12 与心跳**）
- `docs/client-repack.md`（改包）
- `docs/network-setup.md`（网络：NAT / 固定 `10.0.2.2` / adb / MT MCP）
- `docs/playerdb-schema.md`（存档结构）
- `docs/__next-session/NEXT-SESSION-14.md`（**最新交接**：轨迹线同步 A2 逆向完成、实现待做；12=re0hook 注入打通；旧的 1~11 同目录）
- `docs/native-toolchain.md`（Native 工具链：编译 armeabi-v7a / Android bionic .so）
- 开发过程与坑：`Re0_dedicated_server/changelog.md`（最新在最上）
