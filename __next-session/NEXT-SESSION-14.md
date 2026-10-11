# 交接 14（2026-10-11 深夜定稿）—— 本轮主线：**轨迹线同步达成 ✓**；并挖出"旗/格归属"整套机制（含大量地址）

> 上一份 `NEXT-SESSION-13.md`（已封存）。三仓库：`Re0_dedicated_server` / `Re0_dedicated_client` / `docs`。
> 约定见 `CONTRIBUTING.md`（代码与文档分开提交、注明哈希、**不用 `files/modules/` 热换**、APK 放 `re0_apks/`、
> MCP：Everything / MT（需 `adb forward tcp:8787`）/ IDA）。提交作者 `re0-dev <me@mizukoud.icu>`，用户 `zhuWin`。
> 自测：`python -m server.selftest.smoke_field7` → **46 例全过**（本轮每次都跑）。

---

## 0. 本轮成果（用户已确认的）

| ✅ 达成 | 说明 |
|---|---|
| **轨迹线同步** | 断线重连后能看到对方的线（含**压在他人领地上**的线）—— 用户确认 ✓ |
| 他人领地段的线 | 服务端 `FieldSession.advance()` 删掉了"踩到非自己领地就 `trail.clear()`"（客户端在此仍延长线） |
| 幽灵领地"就地消除" | 新增 `#13 ClearManor`（按格清，只清"id 命中 或 CheckDestroy≠0"的格）+ outbox 摊发（**ANR 已修**） |
| **孪生旗的机制级根治** | re0hook **钩住工厂 `CreateManor`**："id 已存在 ⇒ 复用同一对象、只改颜色"。实测 `sameid` 由 56/543 → **0** ✓ |
| 入局颜色 | `#1` 条目第 5 字节 = color（按模式取色：FFA 一人一色 / 团战同队同色） |
| 诊断体系 | 客户端 `ownchk`（归属自检）、`factory`、`line-sync diag`、`clear-manor`；服务端 `PROBE …` |
| 复核文档 | `docs/additional-research/field-manor-ownership-review.md`、`field-trail-line-color.md` |

## 1. ★机制/地址速查（下一轮直接可用，别再重查）

| 机制 | 地址 / 结论 |
|---|---|
| `CGameScene::AddManor(id,packed,size,value,color)` | `0x338FEC`：树里查到就**复用节点**，**但尾部仍调用工厂** `v11[5]=(*vt+228)(id,color)` ⚠️ |
| `CGameSceneClient::CreateManor(id,color)`（**工厂**，CGameScene vt **+228**） | `0x38EBE4`：**每次 `operator new(0x6C)`** ⇒ 上句会把树里的旗**换成新对象**（旧对象仍持格子）|
| 旗 `CManor` 字段 | `+20`=CheckDestroy(0=活) / `+21`=颜色字节 / `+28`=GetManorID / `+24`=scene / `+0x68`=unit 计数 |
| `CManor::CheckDestroy` / `CGameScene::CheckManorDestroy` | `0x33DFBE`（`return *(u8*)(manor+20)`）/ `0x337520`（**只摘树项+销毁，不清格** ✗）|
| 旗树 | `scene+732`（按 id）；`CGameScene::GetManor(id)` `0x336804` |
| 格 → unit | `GetManorUnit/GetLineUnit(x\|y<<16)` —— **TVector2\<short\>：x 低16位 / y 高16位**（写成 `<<8` 会全塌到一格 ✗）. `0x33661C`/`0x336672` |
| 单元 `CManorUnit`(20B) | `+8`=所属旗 / `+12`=坐标 / `+16`=flags(线=bit7) / `+19`=valuation |
| 客户端单元 `CManorUnitClient` | `+20`=scene / `+24`=时间 / **`+28`=父旗颜色** / `+29`=脏标记；`SetParentChangedTime(u32,u8)` `0x392AD4` |
| 格子入旗（客户端） | `CManorClient::AddManorUnit` `0x392F00`（= 旗 vt+28）：`InvalideManorEntity` + 基类 + `SetParentChangedTime` |
| 格子入旗（基类） | `CManor::AddManorUnit(this,x,y,val,a5)` `0x33E424`（**会把格从旧旗 `RemoveUnit`**；会按 valuation 加分）|
| 渲染块 | `CManorEntity`(`TRect`+`CObject3D`) `0x392B28`、`InvalidateManorEntity` `0x38EEE2` —— **按视野流式创建/回收**（"只有视野内正常"来源）|
| 线 | `CManor::CreateLineFromCrossPos` `0x33DEC4` / `CManorLineClient::AddUnit` `0x392CE4` / `CPlayerClient::SetCurLine` `0x394EDC` |
| 刷新显示 | `CGameSceneClient::UpdateRank` `0x38EDD0`（分数/排名/HUD 刷新入口）|
| 动态时间 | `CBaseAppEx::Inst` `0x32F4B0`、`GetCurLocalTickTime` `0x32F4D4` |
| **Thumb 铁律** | 父库全是 Thumb 代码：**用函数指针调用必须置 bit0=1**（本库自己的函数由编译器给，**不要**手动 `\|1`）|

## 2. 本轮"自有协议"（随便改）

- `#24 LineSync`：`[24][u8 nLines]` + 每条 `[u8 oid][u32 manorID][u8 nCells][nCells×(u8 x,u8 y)]`
  （客户端据此①重建线、②可选把 `player+292` 改绑到 `GetManor(manorID)`）
- `#13 ClearManor`：`[13][u32 manorID][u16 n][n×(u8 x,u8 y)]`（客户端**只清** id 命中或 CheckDestroy≠0 的格）

## 3. ★⚠️ 本轮补丁的"适用条件/风险"——下一轮**先做减法**

> ⚠️ **用户在本轮末尾提出一个重要怀疑："幽灵领地"在昨晚（本轮之前）可能根本不存在。**
> 若是，则下面这些补丁都是"为治一个**可能由我们自己引入的**症状"而加的 ⇒ **每条都可能是新问题的来源** ✗。

1. **`#24` 的"过户"**（把"树外活对象"的格用**基类** `AddManorUnit` 迁到树内对象）：实测过户 **100% 成功**
   （`mig=6977 / sameAfter=6978`）✓，但**本地 HUD 面积 0.0% / 本地幽灵观感**依旧 ✗；
   ⚠️ 每格会**加分**（`OnAddUnit`）⇒ 有分数冲高风险。
2. **join 时"对自己的旗全量补发 `#17`"**（走 outbox 摊发）。
3. **`#24` 的 `player+292` 改绑**。
4. **工厂钩子（复用同一对象）** —— 这是**机制级正解** ✓（`CreateManor` 每次 new 是铁证），
   但注意它改变了原始语义；若原始设计**依赖**"换新对象"（例如销毁旧旗），需谨慎。

**建议下一轮先做的实验（最小复现）**：
- 把 1/2/3 **全部停用**（**保留 4**），跑到"昨晚那种局"，看**幽灵领地是否复现**：
  - **不复现** ⇒ 症状确实是我们的补丁造的 ⇒ 逐个回退，最终只保留：**服务端把状态发全**（`#1`/`#17`/`#13`）
    + 客户端**线同步 + 工厂复用**；
  - **仍复现** ⇒ 用 `additional-research/` 两篇复核文档按 §4 定位。

## 4. 仍未解（优先级）

1. **本地视角**：HUD 左上角"领地面积%"= 0.0% ✗、本地那块地像幽灵 ✗（**对手视角正常 ✓，只有颜色错** ✗）；
   且重连后面积**还会丢一部分**（`9476 → 8476` ✗）。
   - 已知：HUD 左上角读的是**面积分**；本轮已（a）客户端过户后 `UpdateRank()`、（b）服务端入局回补 `#23 prop17/13/16/18/5`（`1387a84`）——待复测。
2. **击杀归属**：**圈地杀另一真人**时，圈地者一方不认为自己击杀了、**无击杀分** ✗。
   嫌疑：受害方 `@SELFOUT` 的 `Killer` 为 `nil/0`（`CPlayerClientLua:OnDie(Killer,bIsCollide)`）。**下一轮先加一条日志**即可判定。
3. **对手视角颜色错** ✗。
4. 诊断日志的"何时下线/收进 `--verbose`"（用户口径：服务端 `PROBE …` 将来做成 `--verbose`）。

## 5. 运行 / 部署 / 工具（本轮踩过的坑）

- 三服：version `18080` / world `15062` / field `15063`（`--team-split`）；**改完 field 代码必须重启进程**（否则跑的还是旧代码 ✗ 本轮因此白测过一轮）。
- 客户端诊断：`adb logcat -s re0hook`（`ownchk` / `factory` / `line-sync diag` / `clear-manor`）；标记文件 `/data/user/0/<包名>/files/re0hook.log`。
- 打包：**以 `re0_apks/` 里 mtime 最新的包为基线**，**bop + bili 都封都装**；`.so` 改动**必须封包**。
- 客户端 `.gitignore` 已加 `__pycache__/`、`*.pyc`（`957418f`）。
- **教训（写给下一轮的自己）**：
  1. 诊断要**采样在动作之后**（本轮 `ownchk` 第一版采在过户前 ⇒ 白跑一轮 ✗）；
  2. 上限/预算要**覆盖实测规模**（1200 → 实际需要 6977 ✗）；
  3. 对"可能是野指针"的对象：**先判死活再读写**（`re0_ptr_ok(vptr)` 只证明"首页可读" ✗，`manor+20` 才是权威死活）；
  4. **跨库调用必须置 Thumb 位**（本轮两次 SIGILL 都源于此/相似问题）；
  5. 改完代码**先重启服务/装包再测** ✗。

## 6. 本轮提交（节选，新→旧）

- **server**：`1387a84`(分数回补) `6d1ca11`(修元组解包) `0de64ae`(入局全量补发) `44b3de3`(`#24` 带 id)
  `ea9b675`(`#24` 每条) `f989254`(`#13` 带 id + 填充取色) `cd9a245`(回退 (a)) `1e4fbae`(revert)
  `c374bee`(刷色，已回退) `44b3de3`… 以及更早 `ea9b675`/`8f49125`/`446a5a7`/`607b38f`/`5d0ba60`/`363837b`。
- **client**：`cdd9a17`(UpdateRank) `ad4d1bc`(过户上限) `46930e7`(ownchk sameAfter) `7fe189d`(过户)
  `b8a305d`(ownchk) `9187555`(**工厂复用**) `67dd04a`(修 SIGILL) `cc56948`(工厂钩子) `0216523`(`#24` 带 id)
  `deaa192` `543d9fa` `6ee6e10` `e31d4f0` `78d31bc` `957418f`(.gitignore) …
- **docs**：`962689a`(整体复核) `080cfec`(线色专题) `d8e5c9b`(线同步专题) `b42970b` 等。
