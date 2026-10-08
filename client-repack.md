# 客户端改包联机笔记（MT MCP）

目标：把官方 `粉刷匠大作战_1.3.3.apk` 改成指向本地服务端的包，并跑通登录。
状态：**已实机跑通**（MuMu Android 12）。网络自 2026-10-08 起改为 **NAT（宿主固定 `10.0.2.2`）**，见 [`network-setup.md`](network-setup.md) 与 `version-check-and-update.md` §9。

> **当前底包（2026-10-08）**：拿已含补丁的 `re0_1.3.3_territory_newip.apk`（设备 `/storage/emulated/0/MT2/mcp/`，md5 `4e287e61bc5b3615a44d2fed744dd478`）当底包，
> 只改 `assets/etc/directory.xml`（`<DataPath>`）与 `assets/etc/client_config.xml`（`<ServerList File>`）两处 URL → `http://10.0.2.2:18080`；
> **两处放同一个 edit session，一次 build**；`.so` 已在该底包里，无需重加。
> 产物：`re0_1.3.3_territory_nat.apk`（md5 `bb75a0f1022c8b1e4e984685ab899a03`，已安装）。

## 1. 结论：用「同包名 + 版本域名重定向」，不用共存改包

实测：**改包名共存会让盛大 SDK 崩溃**——`ResourceFinder.getLayoutId()` 用
`getIdentifier(name, "layout", context.getPackageName())` 查资源，而 MT MCP 无法
同步改 `resources.arsc` 里的资源包名，于是返回 0 → `Resources$NotFound: #0x0` → 闪退。
（把 `getPackageName()` 改成 `null` 让系统搜所有包，在 Android 12 上实测仍返回 0。）

因此当前采用最稳方案：

| 项 | 值 |
| --- | --- |
| 包名 | **保持 `com.shandagames.bop`**（需先卸载原版） |
| 输出 | `/storage/emulated/0/MT2/mcp/fenshuajiang_1.3.3_local.apk` |
| 签名 | V1+V2+V3（MT 设置里的签名 key） |
| 唯一改动 | `assets/etc/client_config.xml` 加 `<ServerList File="..."/>` |

> 真要做共存，请用 **MT 图形界面的「APK 共存」**（它会正确改写资源表包名），
> 再用 MCP 在共存包上追加 ServerList。

## 2. APK 改动（MT MCP）

工作区 `cuop1l8b`，会话 `18dc7742`：

在 `assets/etc/client_config.xml` 的 `</Config>` 前插入：
```xml
<ServerList File="http://10.0.2.2:18080/fsj_serverlist.txt"/>
```
依据：native `CGameAppClient::GetServerListPath`（`0x386c00`）在版本服未下发 `server_list`
时回退到 `OnStarted`（`0x387ad6`）解析的 `<ServerList File="..."/>`。

用 MT MCP 重建：
```
mt_apk_open(path="粉刷匠大作战_1.3.3.apk", temporary=false)      # workspaceId
mt_apk_edit_open(workspaceId)                                    # editSessionId
mt_apk_read_text(... locator="zip_entry:assets/etc/client_config.xml")   # 取 targetVersion
mt_apk_edit_text(... locator=..., targetVersion=..., edits=[{mode:"replace_match", matchText:"</Config>", writeText:"..."}])
mt_apk_edit_check(..., runBuildChecks=true)
mt_apk_build(..., outputName="fenshuajiang_1.3.3_local.apk", overwrite=true, sign=true)
```
安装（同包名需先卸载原版）：
```powershell
adb uninstall com.shandagames.bop
adb shell pm install -g -r /storage/emulated/0/MT2/mcp/fenshuajiang_1.3.3_local.apk
```
> `-g` 授予全部权限，避免首次启动弹权限审查。

## 3. 版本服域名重定向（设备 root）

游戏首次版本检查访问的是硬编码域名 `bop.webpatch.sdg-china.com`（80 端口）。
设备 root 后：
```powershell
adb shell "su -c 'echo 10.0.2.2 bop.webpatch.sdg-china.com > /data/local/tmp/hosts; mount -o bind /data/local/tmp/hosts /system/etc/hosts'"
adb shell "su -c 'iptables -t nat -A OUTPUT -p tcp -d 10.0.2.2 --dport 80 -j DNAT --to-destination 10.0.2.2:18080'"
```
（也可让 `version_server` 直接监听 80，省掉 iptables。注意 URL 带 `?time=...`，handler 已忽略 query。）

## 4. 启动服务 + 登录

```powershell
python -m server.world_server --host 0.0.0.0 --port 15062
python -m server.version_server --port 18080 --public-host 10.0.2.2 `
       --world-host 10.0.2.2 --world-port 15062 --data-version 1.3.3.4.7
```
启动游戏 → 盛大 SDK 弹窗 → **游客登录** → 进入新手教程。

实测世界服日志：
```
client connected
CValidateClient account='2812402072' (1040 bytes)
sent CW2C_ValidateResult (accountID=1000000001)
```

## 5. 关于「改 DataPath 免 hosts」（已验证 ✅）

**正确做法**：改 `assets/etc/directory.xml` 里的 `<DataPath>`（不是 `client_config.xml`）：

```xml
<!-- 原值 -->
<DataPath>http://bop.webpatch.sdg-china.com/fenshuajiang/versioninfs/</DataPath>
<!-- 改为本地版本服 -->
<DataPath>http://10.0.2.2:18080/fenshuajiang/versioninfs/</DataPath>
```

客户端会把版本 URL 拼成 `<DataPath><GID>_<PID>/?time=...&client_version=...`，实测：
```
SetBaseWebPath:http://10.0.2.2:18080/fenshuajiang/versioninfs/791000351_A1/?time=...&...
```
于是**无需 hosts、无需 iptables**，版本检查直接打到 `version_server`（其 handler 对含 "version" 的路径都返回 INF）。

> 之前误改了 `client_config.xml` 的 `<DataPath>`，那是本地数据路径，对版本检查无效。
> `config/`(`DesignerPath`)、`ScriptPath` 都是相对 DataPath/RootPath 的，缺资源会回退包内本地资产。

（另外 `gpush_config_path`/`ShareInitUrl` 两个字符串资源可指向同一 host，让 SDK 的 push/share 配置也走本机；非必需。）

## 6. 已实现并实机验证

登录后应答（`server/responses.py`）：`#41→#48`、`#37→#40`、`#49→#52`、`#57→#58`、`#69→#69（空）`。
实机结果：**进入大厅主界面**（昵称 Painter、青铜段位、各模式按钮正常）。

## 7. 待办

* 活动/签到（`#70/#71/#72`）、团队、社交、排行榜（2000+）。
* `#60`（未知 C2W，52B）、`#74` GuestUpgrade 的语义与应答。
* 客户端上报存档的 C2W 包体。
* Field（实时对战）服务器：KCP + 1 字节小包头。
* 共存改包（MT GUI 会正确改资源表包名）后再验证。
