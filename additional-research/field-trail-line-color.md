# 轨迹线"颜色错"（线用固定色 / 与领地不同色）—— 根因与修法

> 结论（2026-10-11 定位并修复，客户端 `a622a06`）：
> **原因不是"线挂错了旗"，而是我 `#24` 重建线时漏了原版"格子入旗"的最后一步 —— 给 unit 记下父旗颜色。**
> 于是线格保留**场景初始化时的固定色**，表现就是用户说的"**线用的第二种颜色**"（且玩家1 恰好"正常"，因为索引 0 的初值与它的色接近）。

---

## 1. 症状与"误导性"的规律
- **玩家 #1 从不出现**、**玩家 #2 起才出现**：线（轨迹线）的颜色 ≠ 自己的领地颜色，看起来像"别人的/第二种颜色"。
- 服务端侧两条取色口径已核对**一致**（`PROBE` 日志：`create_initial_territory … color=N team_color=N`），
  `#24` 的 `diag` 也证实**线挂的旗 id/颜色都正确**：
  ```
  line-sync: applied=1 | diag oid=5 nc=30 why=0 line(id=5,col=6) grid{same=56 sameid=0} rebind=0
  ```
  （`oid=5` 的线挂在 `id=5/col=6`，而服务端 `manor=4(id=5) color=6` ⇒ **客户端的"挂旗"没问题**）
  ⇒ 颜色错**不在服务器、也不在建线的旗选择**，而在**客户端的渲染取色**。

## 2. IDA：原版"格子入旗"的标准收尾（关键证据）
`CManorClient::AddManorUnit`（**`0x392F00`**，= `CManor` 的 vt+28 客户端覆写）：
```c
CManorClient::AddManorUnit(this=manor, x, y, val, a5) {
    CGameSceneClient::InvalideManorEntity(*(manor+24), &pos);      // 刷新该格
    unit = CManor::AddManorUnit(manor, x, y, val, /*a5=*/0);       // 建/取 unit 并入旗
    app  = Gamma::CBaseAppEx::Inst();
    now  = Gamma::CBaseAppEx::GetCurLocalTickTime(app);
    CManorUnitClient::SetParentChangedTime(unit, now, *(u8*)(manor+21));   // ★父旗颜色（manor+21）
    return unit;
}
```
- `CManorUnitClient` 比基类多：`+20`=scene、`+24`=时间、**`+28`=父旗颜色**、`+29`=`0xFF`（脏标记）；
- `SetParentChangedTime(u32 time, u8 parent)`（**`0x392AD4`**）= `+28 = parent; +29 = 0xFF; +24 = time;`
  调用点：`CManorClient::OnNewAddUnit`、`AddManorUnit`、`RemoveAllUnit`、`CManorLineClient::DeleteFromLastTo`。
- ⇒ **每次"某格归属到某面旗"（含旗扩展、清并）都会把 `unit+28` 设成那面旗的颜色**；
  渲染就用这个字段 ⇒ 谁能保证"入旗时设了它"，谁的颜色就对。

## 3. 我的 `#24` 为什么错
重建线时我做了：`CManor::CreateLineFromCrossPos` / `CManorLineClient::AddUnit` / `SetValuation`，
**但没有 `SetParentChangedTime`** ⇒ 那些"线单元"（场景初始化时按格**预分配**）保留着**初始固定值**，
渲染出来就是这个固定色（用户观感"第二种颜色"）。玩家1 之所以看着正常，只是**索引 0 的初值恰好像它的色**。

## 4. 修法（已实现）
`#24` 逐格补上父旗颜色（与 `AddManorUnit` 完全同口径）：
```c
now  = CBaseAppEx::GetCurLocalTickTime(CBaseAppEx::Inst());
pcol = *(u8*)((char*)manor + 21);            // ★旗的颜色（同 AddManorUnit）
… add_unit(line, u, 0); set_val(u, 3); set_parent(u, now, pcol);   // 首格同样要设
```
地址：`SetParentChangedTime`=`0x392AD4`、`CBaseAppEx::Inst`=`0x32F4B0`、`GetCurLocalTickTime`=`0x32F4D4`。

## 5. 教训（可复用的排查套路）
1. **先用探针对齐"数据口径"**（服务端发的色 vs 客户端挂的旗色）⇒ 一次就能把"服务端错 / 客户端错"分开；
2. 客户端的"某类对象颜色不对"，优先去找**原版"同一个动作"的收尾都做了什么**（本例：`AddManorUnit` 的最后一行）
   —— 而不是先去猜"挂错对象"；
3. 场景**预分配**的对象（unit 按格预分配）带"初始固定值"，**任何"手工造状态"的补丁都必须把它补齐**。
