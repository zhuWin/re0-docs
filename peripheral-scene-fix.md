# 外围场景（周边装饰）在 Field 对局中的修复

## 现象
服务器模式（限时/团队）进对局后，场地边缘没有外围装饰（栅栏/围墙/建筑/经验水晶等），
只有光秃秃的网格。

## 根因
外围场景由客户端 `CGameScene::CreateMapItem(mapID)` 生成（读全局 `CMapConfig`，
即包内 `config/map/map.txt` + `mapitem.txt`；模型 `role/mod/map01.ams`、`obj_03.ams`，
`mapitem.txt` 第 15 行是经验盒子/水晶 `role/ani/jingyanhezi.ans`）。

但 `CreateMapItem` **只在自嗨模式的 Lua 被调用**：
`misc/ShellClientLua/CGameClient.lua:439`（`nRoomType == eRT_Endless` 分支）。
服务器模式场景由服务端 `AnswerJoinRoomSucceed` 建立，之后**没有任何人调用** `CreateMapItem`
（native 也无其它调用点，`CGameScene::OnSceneCreated`/`Create` 都不调），所以外围场景缺失。

## 修复：改客户端 Lua（一行）
在 `misc/ShellClientLua/connect/CGameConnToFieldLua.lua` 的
`function CGameConnToFieldLua:AnswerJoinRoomSucceed()` 末尾加：

```lua
	local pScene = g_App:GetScene();
	if pScene then
		local pSceneInfo = pScene:GetSceneInfo();
		if pSceneInfo then
			pScene:CreateMapItem( pSceneInfo:RandMapID( 0xFFFF ) );
		end
	end
```

实测 logcat：`CreateMapItem ok=true`，场地边缘出现栅栏/建筑/绿植（经验水晶随之出现）。

## 改包步骤（MT MCP + gamma_formats.py）
客户端 Lua 打包在 `assets/misc/ShellClientLua/<dir>/<hash>.r`。`.r` 格式 =
连续 `[u32 len][原始数据]`（**未压缩**），见 `Gamma引擎相关/gamma_formats.py`。

1. 从 APK 抽出对应 `.r`：
   `mt_file_copy_workspace_entry(direction=workspace_to_local, locator="zip_entry:assets/misc/ShellClientLua/connect/<hash>.r", localPath=<设备路径>)`
2. `adb pull` 到主机，`gamma_formats.py r-unpack <r> <dir>` → 得到各 Lua（record 顺序即 filelist 成员顺序；
   `connect/` 里 record0 = `CGameConnToFieldLua.lua`，record1 = `CGameConnToWorldLua.lua`）。
3. 用编辑器改对应 Lua（保持 UTF-8；文件用 CRLF）。
4. `gamma_formats.py r-pack <new.r> <rec0> <rec1> ...`（**顺序必须与原 `.r` 一致**）。
5. `adb push` 回设备，`mt_file_copy_workspace_entry(direction=local_to_edit_session, editSessionId=<editSessionId>, locator=<同一个 zip_entry>, localPath=<设备路径>, overwrite=true)`。
6. `mt_apk_build(outputName=..., sign=true)` → `adb pull` → `adb install -r -g` → **`pm clear`**。

> ⚠️ 必须 `pm clear`：客户端会把解压后的 Lua 缓存到 `external:/cache/`（应用数据），
> `install -r` 会保留旧缓存，导致新 `.r` 不生效（Lua 还是旧的）。

## 备注
- `.r` 文件名里的哈希不是内容 MD5（实测不符），所以改内容不必改名、也不必改 filelist。
- 之后要恢复原版，把 `re0_1.3.3.apk` 重装 + `pm clear` 即可。
