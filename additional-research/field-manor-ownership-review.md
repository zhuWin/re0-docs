# 领地/旗/线 归属一致性 —— 整体复核（2026-10-11 深夜）

> 目的：把"幽灵领地 / 领地清零 / 线色≠地色 / HUD% 递减 / 拖不出线"这一族的**全部机制与代码面**收敛成**一张图**，
> 并指出**当前唯一未收束的矛盾**，避免继续"打一枪换一个地方"。
> 相关：`field-trail-line-color.md`（线色专题）、`Re0_dedicated_client/TODO.md`（沿革）、两仓 CHANGELOG。

---

## 0. 结论先行（一句话）

**问题的总根源是"领地格子的归属（`unit+8`）可能指向'不再是场景当前认领的那面旗'的对象"。**
服务端只掌握"某格归某人"，而客户端把"归属"实现为**格 → 旗对象指针**；
只要这个指针指向的对象 `≠ GetManor(id)`（场景旗树里该 id 的当前对象），就会出现：
格子渲染正常却"不属于你"（不能拖线、HUD 不计、死亡不变灰、颜色取自被指对象）。

**当前唯一未收束的矛盾**（最新实测）：
```
diag oid=5 … line(id=5,col=6) grid{same=1 sameid=6038 other=50} rebind=1
```
→ **同 id 仍存在"两面旗对象"（6038 格挂在非树内对象上）**，而树内对象只有 1 格 ⇒ 重绑到树内对象后 HUD% 掉。
⇒ 必须先弄清"为什么格子的 `unit+8` 会指向树外对象"，再谈修法。

---

## 1. 领域模型（含地址，全部 IDA 复核）

| 概念 | 对象 | 关键字段 | 地址 |
|---|---|---|---|
| 场景 | `CGameScene` / `CGameSceneClient` | 旗树 `scene+732`（id→旗）；格表 `scene[173]`(旗 unit)/`scene[174]`(线 unit)，24B/格，`+4`=unit 指针 | — |
| 格 | 24B 记录 | 读作 `GetManorUnit/GetLineUnit(x|y<<16)`(=TVector2<short>! x 低16/y 高16) | `0x33661C`/`0x336672` |
| 单元 | `CManorUnit`(20B) | `+8`=所属旗(**归属**)、`+12`=坐标、`+16`=flags(线=bit7)、`+19`=valuation | — |
| 单元的客户端扩展 | `CManorUnitClient` | `+20`=scene、`+24`=时间、**`+28`=父旗颜色**、`+29`=脏标记 | ctor `0x392AA2` |
| 旗 | `CManor`/`CManorClient` | `+20`=**CheckDestroy 标志**(0=活)、**`+21`=颜色字节**、`+28`=GetManorID、`+24`=scene、unit 链表 | `GetManorID` `0x36DF9C`、`CheckDestroy` `0x33DFBE` |
| 旗的创建 | `CGameScene::AddManor(id, packed, size, value, color)` | 树里查到就复用节点；**但尾部仍调用工厂** | `0x338FEC` |
| 工厂 | `CGameSceneClient::CreateManor(id, color)` | **`operator new(0x6C)`+ctor —— 每次都新建** ⚠️ | `0x38EBE4` |
| 格子入旗 | `CManorClient::AddManorUnit(x, y, val, flag)` | `InvalideManorEntity` + `CManor::AddManorUnit`(会把格从旧旗摘除) + `SetParentChangedTime(unit, now, 父旗颜色)` | `0x392F00` |
| 旗的销毁 | `CManor::CheckDestroy`=`*(u8*)(旗+20)`；`CGameScene::CheckManorDestroy` 遍历树、销毁"该销毁"的 | — | `0x33DFBE` / `0x337520` |
| 渲染块 | `CManorEntity`（`TRect`+`CObject3D`），按矩形块随视野创建/回收 | ⇒ 视野外的块不重建（"只有视野内正常"现象） | `0x392B28`、`InvalidateManorEntity` `0x38EEE2` |
| 线的重建 | `CManor::CreateLineFromCrossPos` / `CManorLineClient::AddUnit` / `SetCurLine` | 线格同样要 `SetParentChangedTime` 才有正确父旗色 | `0x33DEC4`/`0x392CE4`/`0x394EDC` |

## 2. 协议路径（谁在改"归属"）

| 消息 | 作用 | 对"归属"的影响 |
|---|---|---|
| `#1`（入局） | 21B 头 + RLE 网格 + `manorCount` 条目(`[u32 manorID][u8 color]`) + 道具 | **建旗树 + 按条目序号铺格**（格子被 `AddManorUnit` 归到"该条目 id 的旗"） |
| `#17`（建旗/扩展） | `AddManor(id, packed, size, value, color)`；`size≠0` ⇒ `CManor::Init` 方形填空 | **把手覆盖到的格改归到"该 id 的当前对象"**（`Init`→`AddManorUnit`→旧旗 `RemoveUnit`） |
| `#2`（玩家创建/绑定） | ctx `SPC_TEAM_ID` → `GetManor(id)` → 写 `player+292` | **决定"我的旗"是谁**（HUD/画线/死亡判定都用它） |
| `#3`（销毁） | `killerID!=0`=死亡表现；`==0`=`DestroyPlayer`+`CManor::RemovePlayer` | 后者可能触发 `~CManor`（**不会清格**！见下） |
| 服务端 `#13`（我们加的） | 按格清（带目标旗 id） | 客户端 `RemoveUnit`（只清"id 命中 或 已死"的格） |
| 服务端 `#24`（我们加的） | 线同步 + `u32 manorID`（服务端期望的旗 id） | 客户端可把 `player+292` 改绑到 `GetManor(id)` |

## 3. 已确认的机制级事实（都有实证）

1. **`~CManor` 不清格**：`~CManor`(`0x33E9C8`) 只清两棵 Rb 树 + 自身解链 ⇒ 旗销毁后**格子仍在场景表里**（→ 曾经的"幽灵"来源）。
2. **`CreateManor` 每次都 `new`**（伪码铁证）⇒ `AddManor` 在"id 已存在"时也会把树里的旗指针**换成新对象**⇒
   旧对象失去身份却仍持有格子。**已用 re0hook 钩子改为"id 已存在则复用同一对象 + 只改色"** ✓
   （实测日志已从 `sameid=56/543` 降到 `sameid=0` 多轮，钩子生效 ✓）。
3. **`manor+20` = CheckDestroy 标志**（游戏权威死活判据），`manor+21` = 颜色字节 ✓。
4. **格子的 `unit+28`（父旗色）**在"格子入旗"时由 `SetParentChangedTime` 写入 ⇒ 我们重建线时必须补这一步（否则线用"场景初始固定色"）✓ 已修。
5. **`GetLineUnit/GetManorUnit` 收 `TVector2<short>`**：**x 低16位 / y 高16位**（写成 `<<8` 会导致所有格塌到同一格 ✓ 曾因此崩）。
6. **视野外的 `CManorEntity` 块不重建** ⇒ "只有视野内的领地正常" ✓。
7. **per-life 旗 id**：服务端每次重建旗分配**新 id**（`alloc_manor_id`，11+/大数）⇒ 客户端里同一"坑位"历史上会出现多个**不同 id** 的旗 ⇒ 地盘容易分散在多个旗对象上。

## 4. 已做过的修补（按时间）与其**适用条件**

| 补丁 | 目的 | 前提/局限 |
|---|---|---|
| `#1` 条目第 5 字节=color | 修"入局全变错误红" | 无条件正确 ✓ |
| `#1` 条目 manorID=活旗 id | 修"幽灵旗" | 只在"网格 nibble ↔ 条目 id 自洽"时正确 |
| `#13` 按格清（带目标 id，只清 id 命中/已死） | 清幽灵（死亡/出局） | 依赖"格子的 owner id 与目标 id 一致" |
| `#24` 线同步（+ `SetParentChangedTime`） | 重连者看到别人的线 | ✓ 用户确认已修 |
| 工厂钩子（复用同一对象） | 治"孪生旗"总根源 | ✓ 生效（`sameid=0` 多轮） |
| `#24` 带 `u32 manorID` + 重绑 `+292` | 修"我的旗只拥有一部分格" | ⚠️ **依赖 `GetManor(id)` 的对象真的拥有那些格**（最新实测**不成立**，见 §5） |
| 入局时"自己的旗全量补发 `#17`" | 补齐"自己的格既不进网格也不补发" | ⚠️ 只补**自己**的旗；**别人**的格依赖 `#1` 网格重新入旗 |

## 5. ★当前唯一未收束的矛盾（必须先用日志定死）

最新实测（重连后）：
```
diag oid=5 line(id=5,col=6) grid{same=1 sameid=6038 other=50} rebind=1
diag oid=1 line(id=1,col=2) grid{same=25 sameid=0  other=0}   rebind=0
```
- `sameid=6038` ⇒ **存在"id 相同、但对象不同"的旗**，它持有 6038 格；而**树内**对象（`GetManor(5)`）只 1 格；
- `#24` 重绑到树内对象 ⇒ HUD% 从 43%→21%、31%→24.2%（**少的那部分就是"树外对象"持有的格**）；
- 线同步 ✓（用户确认）、清零已不再发生 ✓。

**候选解释（需一条自检日志区分）**：
- **(A) 场景/树被重建，而"格表"沿用旧对象**：重连时若 `SwitchGame` 只重建旗树/玩家而格表里的 `unit+8` 仍指旧对象 ⇒ 树里 `factory NEW`（实测有 `factory NEW id=8` 出现在晚期 ✓）而格子还在旧对象上 ✓✓ **最像**；
- **(B) 钩子没覆盖某条创建路径**（例如另一处直接调 `CManorClient::CManorClient` 而绕过 `AddManor`）；
- **(C) 服务端 per-life 新 id 与客户端历史 id 交叉**，导致"同一个 id 既是新树对象、又是旧格对象"。

## 6. 下一步（**一条自检日志 + 一个决定**）

1. **加"归属自检"日志**（re0hook，`#24` 时对每个在场真人打一条）：
   ```
   own oid=5 server_id=5 tree=0x… (id=5,col=6,cells=1) plus=1x(0x…,id=5,col=6,cells=6038)
   player292=0x… (id=5,col=6) sameid=6038 same=1
   ```
   ⇒ 一条就能区分 (A)/(B)/(C)：**树对象 vs 持有格的对象是不是同一指针**、以及"多出来的对象"有几个。
2. 若确认 **(A)** ⇒ 修法：**重连后对"所有在场真人"都做一次全量 `#17` 补发**（不只自己）——
   因为 `#17`→`AddManor`→工厂(复用)→`Init`→`AddManorUnit` 会把覆盖到的格**改归到树内对象** ✓；
   或者客户端侧：在 `#24` 里对"同 id 的树外对象"持有的格做**过户**（用正确的 `AddManorUnit` 参数约定：`(manor, x, y, val, 0)`）。
3. 若确认 **(B)** ⇒ 扩大钩子覆盖（把 `CManorClient::CManorClient` 也纳入监控）。
4. 无论哪种，**都要先有 §6.1 那条日志**，避免再猜。
