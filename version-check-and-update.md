# 版本检测与 APK 下发研究笔记

来源：`libShellClient.so` 逆向（类 `CAppUpdateMgr`）+ Lua 侧 `CGameLogin.lua`。
目标：说明服务端如何让客户端完成版本检查，以及**如何正确下发 APK 包体**。

---

## 0. 结论速览

* 版本检查 = 一次 HTTP GET 拉取 **远程 INF**（就是 `version.inf` 那种键值文件），由 `CAppUpdateMgr` 解析。
* 客户端**不强制签名**，但会做：
  * `Md5` 校验（`CheckMd5`，`0x382910`）；
  * 把下载到的 APK 当 **ZIP** 打开、逐条目 `crc32` 校验（`CheckNative`，`0x3822d8`）。
* 通过校验后写入 `external:/bin/GameClient.apk`，再通过 JNI 调 Java `rebootByUpdated(String apkPath)` 触发安装。
* 所以「正确发送 APK」= **served 文件必须是一个结构完整、CRC 正确的合法 APK/ZIP**；`Md5` 必须与文件一致；`Size` 只用于空间判断。
* 本版本 Android 只读两条代码更新项：`[AndroidCode]` 和 `[AndroidCoreCode_armeabi-v7a]`（后者可选）。
* 版本服务器返回的 `[ServerList] URL` 会 `SetCmdLine("server_list", url)` → 决定 `GetServerListPath()`，**优先级高于本地配置**。

---

## 1. 涉及到的本地文件

| 路径 | 用途 |
| --- | --- |
| `assets/version.inf` / `assets/etc/version.inf` | 本地包版本：`[Data] Version/URL`，`[client] ver`（`CPlayerDB` 版本），`[svn]` 表 |
| `assets/etc/media.inf` | `[Media] Code/SDKType`（渠道/媒体），首次更新后写 `[Media] Actived=1` |
| `assets/etc/client_config.xml` | 启动配置（搜索路径等）；本地也可覆盖 ServerList |
| `assets/etc/appstring.txt` | 更新界面用的字符串表 |

`CAppUpdateMgr::Init`（`0x382db0`）：
1. 载入 `appstring.txt`；
2. 打开本地 `version.inf`，读 `[client] ver`（无则用 `GetNativeModuleVersion()`）；
3. 读 `[svn]` 所有键值；
4. 从启动配置读 `[userdata] url_param`；
5. 组装查询串：`time=<NatureTime>&client_version=<NativeVersion>&package_version=<NativeModuleVersion>&shell_version=<ModuleVersion 1.3.3.4.7>[&user_param=<url_param>]`。

---

## 2. 更新流程

```
CGameAppClient::OnStarted
   └─ CAppUpdateMgr::Init(...)                       # 读本地版本/配置
CAppUpdateMgr::OnInited                              # 0x381fb4，挂文件回调
CLoadingMsgTips::OnCreated                           # 0x392188
   └─ GetUpdateInfoUrl()  →  GET <UpdateInfo URL>?time=<ts>   # 拉远程 version.inf
        └─ CAppUpdateMgr::OnLoadedEnd → OnNewCodeVersionRetrieved(CIniFile*)   # 0x38370c
             ├─ 解析 [Media]/[UpdateInfo]/[Stat]/[ServerList]/[Data]/[ChannelShare]
             ├─ CheckStorageSpace(0xA00000 = 10MB)
             ├─ 读两条 code 项（AndroidCode / AndroidCoreCode_armeabi-v7a）
             │    Version / Size / Md5 / URL（AndroidCode 还读 Signature）
             ├─ 与本地版本比较，标记是否需要更新
             └─ OnPackageInfoRetrieved → CUpdateWnd::ShowDownloadInfo → DownLoadNewData
                  ├─ 下载 AndroidCode（APK） → OnNewNativeCodeLoaded  # 0x382648
                  └─ 下载 AndroidCoreCode    → OnNewCoreCodeLoaded     # 0x382aac
```

* `GetUpdateInfoUrl`（`0x383608`）在 URL 后追加 `?time=<GammaTime>`；首次的 base URL 来自本地配置/内置默认，**首次响应里的 `[UpdateInfo] URL` 会被缓存供后续检查使用**（`OnNewCodeVersionRetrieved` 中 `sub_44F158(this+92, ...)`）。
* `DownLoadNewData` 还会读 `[UpdateData]` 节点属性 `Extract` / `Download`；当数据路径是 `pkgroot:/`（本地）时强制 `Download=0, Extract=0`。

---

## 3. 远程 version.inf 必需 Sections / Keys

客户端**读取（`GetString`/`GetInteger`）的键**如下，服务端按需给足：

```ini
[Review]
; 可选：审核模式覆盖。Version 与本地 svn "src" 不同则忽略
Version = 
Path    = 

[Media]
Code    = <渠道码，如 uc / 37wan>      ; 空则回退读本地 media.inf
SDKType = 

[UpdateInfo]
URL = http://<版本服务器>/updateinfo.txt   ; 供下次检查使用

[Stat]
ActiveUrl = http://<统计>/saveActiveData.php   ; 首次激活上报（?mac=&channel=）

[ServerList]
URL = http://<版本服务器>/fsj_serverlist.txt   ; -> GetServerListPath()

[Data]
URL = http://<资源服务器>/<game>/data/     ; -> "netmusic_path"，也是数据包根

[ChannelShare]
URL =                                     ; -> "channel_share"，可空

[Silent]
Size = <静默更新总字节数，仅用于空间判断，可填 0>

[AndroidCode]                              ; = 客户端 APK，GetNativeName()="GameClient.apk"
Version   = 1.3.3.4.7                     ; CVersion 字符串，用于与本地比较
Size      = <APK 字节数>
Md5       = <APK 文件的 32 位小写 md5>
URL       = http://<下载服务器>/GameClient_<md5>_<ver>.apk
Signature = <可选，与 GetApplicationSignature() 比对>

[AndroidCoreCode_armeabi-v7a]              ; = libShellClient.soz（可选）
Version = 
Size    = 
Md5     = 
URL     = 
```

> `[AndroidCode]` 的 `URL` 必须能被 `GammaFileMgr` 直接 GET 下载（HTTP/HTTPS）。`Size` 用于 `CheckStorageSpace`（需 ≥ `Size + 10MB`）。

---

## 4. APK 下发与校验细节（核心）

### 4.1 名字
`CAndroidSDKInterface::GetNativeName()`（`0x3c64d8`）→ 固定返回 **`"GameClient.apk"`**。

### 4.2 ZIP/CRC 校验 —— `CheckNative`（`0x3822d8`）
```c
unzOpen2(data, zlib_callback);          // minizip，把下载内容当 ZIP/APK
unzGoToFirstFile();
do {
    unzOpenCurrentFile();
    unzGetCurrentFileInfo(&info);
    read(info.uncompressed_size);
    if (read != size || crc32(0, buf, size) != info.crc) FAIL;   // 逐条目 CRC 校验
    unzCloseCurrentFile();
} while (unzGoToNextFile()==0);
```
→ **服务端必须提供一个真实的、每个条目 CRC 都正确的 APK**。损坏的 zip / CRC 不符会被判失败（`ShowLoadingMsg(3)`）。

### 4.3 Md5 校验 —— `CheckMd5`（`0x382910`）
比较下载文件的 MD5 与 INF `Md5` 字段，不一致 → 失败。

### 4.4 落盘与安装
* `WriteCache(GetNativeName(), data)`（`0x382528`）：先写 `external:/bin/GameClient.apk.tmp`，成功再 `rename` 为 `external:/bin/GameClient.apk`（`GetCacheFileName`，`0x382278`）。
* `Reboot(path)`（`0x382460`）：JNI `CallVoidMethod(mainActivity, "rebootByUpdated", "(Ljava/lang/String;)V", jpath)` → Java 侧拉起安装/重启。

所以服务端只需：
1. 托管任意真实 APK 文件，路径与 `[AndroidCode] URL` 一致；
2. `Size`/`Md5` 如实填写；
3. `Version` 高于本地版本以触发下载。

---

## 5. `[AndroidCoreCode_*]`（.soz）

* 同样读 `Version/Size/Md5/URL`，但没有 `Signature` 项。
* 对应 native 库包 `libShellClient.soz`，由 `CheckNative`/`OnNewCoreCodeLoaded` 处理（同为 ZIP CRC 校验）。
* 若只关心「能进游戏」，可以**省略此项**或让 `Version` 不触发更新。

---

## 6. ServerList 优先级

* `OnNewCodeVersionRetrieved` 里 `[ServerList] URL` → `SetCmdLine("server_list", url)`。
* Lua `CGameLogin:OnWndShow` 调 `g_App:GetServerListPath()`；该函数（native `0x386c00`）优先返回联网配置的 `server_list`，没有才回退本地。
* 因此：**版本服务器回应里的 `[ServerList]` 会覆盖本地配置**（与另一位开发者的结论一致）。

---

## 7. 最小实现建议

版本服务器是一个纯静态 HTTP 服务即可：

```
GET /version.inf  ->  上面的 INF（[AndroidCode] 指向你的 APK）
GET /GameClient_<md5>_<ver>.apk -> 真实 APK 字节
GET /fsj_serverlist.txt -> ID\tIP\tPort\tOpen\tDesc
```

* 若不想触发 APK 更新：让 `[AndroidCode] Version` ≤ 本地版本（本地为 `1.3.3.4.7`），或干脆不写 `[AndroidCode]`。
* 若想触发：`Version` 用 `1.3.3.4.8` 以上 + 提供合法 APK + 正确 `Md5`。
* `[AndroidCode] Signature` 会与 `GetApplicationSignature()` 比较；不填则跳过签名判断。**改包共存时若填了签名需保证匹配**。

---

## 8. TODO / 待确认

* ~~首次版本请求的 base URL 来源~~ **已确认**，见 §9。
* `[Review]` 审核模式分支的具体用途。
* `[Media]` 渠道码是否影响服务端行为（当前看只影响统计上报 `?channel=`）。

---

## 9. 实机验证补充（2026-10-03）

### 9.1 首次版本请求 base URL（已确认）

客户端启动后请求：
```
http://bop.webpatch.sdg-china.com/fenshuajiang/versioninfs/<GID>_<PID>/?time=<ms>&client_version=1.3.2.4&package_version=1.3.3&shell_version=1.3.3.4.7
```
* `<GID>_<PID>` 来自 SDK（`{"GID":"791000351","PID":"A1"}`），例如 `791000351_A1`。
* `client_version` 来自本地 `version.inf [client] ver`（本包为 `1.3.2.4`）；
  `package_version` = APK versionName（`1.3.3`）；`shell_version` = 原生模块版本 `1.3.3.4.7`。
* base URL 来自包内 **`assets/etc/directory.xml` 的 `<DataPath>`**（原值 `http://bop.webpatch.sdg-china.com/fenshuajiang/versioninfs/`）。
  把它改成我们的版本服即可，**无需 hosts**：
  ```xml
  <DataPath>http://192.168.173.118:18080/fenshuajiang/versioninfs/</DataPath>
  ```
  客户端会拼成 `<DataPath><GID>_<PID>/?time=...`（见 §9.3 实测日志）。

### 9.2 远程 version.inf 必须同时满足两个解析器

同一个文件会被 **两个**解析器读取：

1. `CAppUpdateMgr::OnNewCodeVersionRetrieved` → `[Media]/[UpdateInfo]/[Stat]/[ServerList]/[Data] URL/[ChannelShare]/[Silent]/[AndroidCode]/[AndroidCoreCode_*]`。
2. `Gamma::CPackageMgr::OnLoadVersionFile`（`0x272560`）→ 读 **`[Data] Version`**，据此拼接
   `filelist_<Version>.r`（或 `.z`）并加载本地 `assets/filelist_*.r`。

**`[Data] Version` 缺失会导致空指针崩溃**（SIGSEGV，fault addr 0x1）。本包的本地文件是
`assets/filelist_1.3.3.4.7.r`，所以必须：
```ini
[Data]
Version = 1.3.3.4.7
URL = http://<host>:18080/data/
```
（注意：要与 **`filelist_*.r` 的文件名一致**，不是 `[client] ver` 的 1.3.2.4。）

### 9.3 实机联机流程（MuMu / 桥接 192.168.173.0/24）

1. 改包（两种配置即可，**不用 hosts/iptables**）：
   * `assets/etc/directory.xml`：`<DataPath>http://192.168.173.118:18080/fenshuajiang/versioninfs/</DataPath>`
   * `assets/etc/client_config.xml`：`<ServerList File="http://192.168.173.118:18080/fsj_serverlist.txt"/>`
2. 启动服务：
```powershell
python -m server.world_server --host 0.0.0.0 --port 15062
python -m server.version_server --port 18080 --public-host 192.168.173.118 `
       --world-host 192.168.173.118 --world-port 15062 --data-version 1.3.3.4.7
```
3. 安装启动即可登录。实测客户端请求：
```
SetBaseWebPath:http://192.168.173.118:18080/fenshuajiang/versioninfs/791000351_A1/?time=...
GET /fsj_serverlist.txt 200
```

实测结果（世界服日志）：
```
client connected
CValidateClient account='2812402072' (1040 bytes)
sent CW2C_ValidateResult (accountID=1000000001)
C2W #41 GetAllRecordNew
C2W #60 unknown (52 bytes)
```
客户端随后进入新手教程场景 —— **登录握手完全跑通**。

> 注：盛大 SDK 服务器 `mgame.sdo.com` 目前仍在线，可用「游客登录」拿到账号，
> 因此**不需要**跳过登录的 Lua hack。

