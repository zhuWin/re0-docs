# 联机网络定档：NAT + 固定 `10.0.2.2`（2026-10-08）

> 结论：模拟器（MuMu）**关掉桥接、跑 NAT**。这样宿主在模拟器里永远是 `10.0.2.2`、
> 模拟器自身永远是 `10.0.2.15`，**换任何物理 Wi-Fi / 热点 / 路由器都不用改任何配置**。

## 1. 固定地址表

| 角色 | 地址 | 说明 |
| --- | --- | --- |
| 宿主（= 我们的服务端） | **`10.0.2.2`** | NAT 网关；模拟器里访问它即到本机 |
| 模拟器 guest | `10.0.2.15` | 每个实例各自独立 NAT，地址都一样 |
| DNS（NAT 内置） | `10.0.2.3` | 一般不用 |
| 设备 adb（实例 2） | `127.0.0.1:16448` | 各实例端口不同，见 `MuMuManager info -v <n>` |
| MT MCP | `http://127.0.0.1:8787/mcp` | 先 `adb forward tcp:8787 tcp:8787`（见下）；MCP 只监听 guest loopback，故 `10.0.2.15:8787` 会被 guest 重置 |

## 2. 为什么不用「桥接物理网卡」/「Host-Only」

- **桥接物理网卡**：guest 变成物理局域网 IP（随当前 Wi-Fi/热点变），所以每换一次环境都要把
  `DataPath / ServerList / FIELD_HOST / 启动参数` 全部改一遍 —— 这就是要根治的痛点。
- **MuMu 的 Host-Only**：MuMu UI 只暴露「网络桥接模式」开关；底层 VBox 有 Host-Only 组件
  （`VBoxNetAdp` + `VBoxNetDHCP`，甚至 `192.168.56.0/24` 的 DHCP 都注册好了），
  但**把普通网卡桥接到 host-only 虚拟网卡会被 VBox 内核拒绝**（实测启动失败）：
  ```
  IntNet#0: szNetwork={HostInterfaceNetworking-VirtualBox Host-Only Ethernet Adapter}
  VMSetError: DrvIntNet.cpp rc=VERR_INTNET_FLT_IF_NOT_FOUND
    "The networking interface to filter was not found"
  ```
  桥接用的 `NetFlt/NetLwf` 过滤器无法挂到 host-only miniport 上；VMware 的 host-only 网卡
  （`VMnet1/8`）也没绑 VBox 桥接过滤器，桥过去同样报错。
- **NAT**：`10.0.2.0/24` 与物理网络完全无关，天然固定；且游戏侧全部是**客户端主动外连**
  （HTTP 版本服 → TCP World → UDP Field），服务端只在同一会话回包，NAT 完全够用。

> 关闭桥接 = NAT（不是「不通」）。开着桥接时 `net_bridge_open=true`、激活 `BridgedInterface`；
> 关掉时激活 `NAT`（`MThost vm_config.json` 里有 NAT 端口转发，guest_ip `10.0.2.15`）。

## 3. 需要改的固定点（全部指向 `10.0.2.2`）

| 位置 | 值 |
| --- | --- |
| `server/world_server.py` `FIELD_HOST` | `"10.0.2.2"`（已改） |
| `version_server` 启动 `--public-host / --world-host` | `10.0.2.2`（默认已是） |
| APK `assets/etc/directory.xml` `<DataPath>` | `http://10.0.2.2:18080/fenshuajiang/versioninfs/` |
| APK `assets/etc/client_config.xml` `<ServerList File=...>` | `http://10.0.2.2:18080/fsj_serverlist.txt` |

因为 `directory.xml` 的 `<DataPath>` 直接指向本机版本服，**不再需要 hosts / iptables**。

## 4. 实测验证（2026-10-08，实例 2）

```
guest: wlan0 = 10.0.2.15/24        host(网关) = 10.0.2.2
ping 10.0.2.2                 → 通 (~0.2ms)
TCP  guest → 10.0.2.2:18080   → 宿主收到  (TCP-OK)
UDP  guest → 10.0.2.2:15063   → 宿主收到  (UDP-OK data=PING)
```

自检命令（宿主侧 / 设备侧）：

```powershell
# 宿主：确认 NAT 网关可达（从设备侧）
& 'D:\Program Files\Netease\MuMu\nx_main\MuMuManager.exe' adb --vmindex 2 --cmd "shell ping -c 2 10.0.2.2"
# 设备侧 curl 本地版本服
& '...\MuMuManager.exe' adb --vmindex 2 --cmd "shell curl -s -m 5 -o /dev/null -w 'HTTP %{http_code}\n' http://10.0.2.2:18080/"
```

## 5. 相关脚本

- 开关桥接 / 切 NAT（需关机改）：`MuMuManager.exe setting --vmindex 2 --key net_bridge_open --value false`
- 查看网络项：`MuMuManager.exe setting --vmindex 2 --all_writable`
- 实例 2 当前：`net_bridge_open=false`（NAT），adb `127.0.0.1:16448`。
- MT MCP 端口转发：`adb -s 127.0.0.1:16448 forward tcp:8787 tcp:8787`（adb/模拟器重启后需重加）；
  `opencode.json` 的 `mt` url 用 `http://127.0.0.1:8787/mcp`。
