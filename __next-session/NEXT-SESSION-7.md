# 交接 7（2026-10-08）—— 击杀归属 / Magic9 固化 / 铁头 全线打通 + 结算·清地·倒计时修复

> 上一份见 `NEXT-SESSION-6.md`（已封存）。本轮（第 7 轮）**已完成**。
> 服务端仓库：`Re0_dedicated_server`；客户端仓库：`Re0_dedicated_client`。所有改动均已提交（未 push）。

## 0. 本轮主线成果（速览）

1. **多真人同场收尾**
   - Match 级灭队/结算（`MATCH.teams_out` + `eval_teams_out`）：全员出局→出局队**不重生**；只剩一队存活→
     **所有会话一起结算**；己方出局且场上无其他真人→立即结算；出局队**清地**（服务端 TERRITORY/OWNER + 客户端）。
   - 成员级积分：`MATCH.territory_owner`（初始领地队内**平摊**、新领地归**绘制者**）；结算页成员按贡献排序、
     `playerRank` 跟随；排行榜改"**每人一条**"（`director_id`=**本人 objectID**，客户端按队求和为队分）。
   - 连击分实时推送（`#23 prop18`）。
2. **击杀归属**（`2184bdf` + 客户端重打包）：`@SELFOUT/@ENEMYOUT <killerOid>`（旧客户端兼容）；
   `#3` 广播带 killerID；击杀分/掉落归击杀者；`_credit_kill()` 统一口径。
3. **★Magic9 轨迹固化**（根因链修复）：`#19 UseSkill` **回发本机** → 施法者本机执行固化（**视觉 + 本地判死**）；
   服务端 `_cast_solidify` 保证归属（不再用 `#17`，避免"假领地"）。
4. **★铁头（技能5 / magic7 = property 9 击杀半径）**：服务端 `check_concrete_kills()`（开盾期格距 ≤3 的敌队真人/AI
   → 击杀）；**根因**：`last_px` 被"整段滑动 + 64 步截断"算错（见 §1）→ 已改为取 `C2F #2` 消息里的**当前位置**。
5. **死亡/出局同步**：AI 死亡广播（**服务端主动判死走 Die 分支→有动画**；客户端上报走 destroy 防二次死亡）；
   出局队尸体销毁；出局清地（客户端 `#3(id,0)`→`DestroyPlayer+CManor::RemovePlayer` 连领地一起清）。
6. **倒计时同步**：`#1 +10`（`GetTimeRemain`）改发 **Match 级剩余时间**（原来恒发满 300s → 后加入者不同步）。
7. 其它：水晶归属（**本队领地覆盖 > 仅路过**）；出局队排行归 0；AI 重生改**安全格**（`_safe_spawn_cell`，
   本队领地→空格→原始点，复刻 Teambattlerebornsaferange）；`last_px` 修复让**拾取更精准**（用户确认）。

## 1. 关键机制（本轮逆向/实证，务必记住）

- **客户端"按键放技能只发 `C2F #10`、不本地执行"** → 服务端必须把 `#19 UseSkill` **回发本机**；
  否则施法者永远没有本地效果（固化看不到、铁头杀不动、其它技能同理）。
- **`C2F #2` 是"整段滑动"**：`[u16 pos][u16 target][u16 speed][u32 t]`；`pos` = **当前格**（客户端权威，
  随滑动逐帧前进），`target` = 目标格。**`last_px` 必须取 `pos`**（用步进结果会被 `steps<64` 上限截断 → 错 64 格，
  实测把 (23,55) 算成 (87,55)）。
- **魔法注册表**（`CMagicPropertyPool::C2` @`0x33d706`）：
  `1`速度 `3`视野 `4/5/6`=分数加成(prop19/20/21) **`7`=`CMPPropertyModifyer(9)`（prop9=击杀半径=铁头）**
  `8`=prop10（拾取范围）**`9`=`CMPConcrete` → `CPlayer::ConcreteLine`(vt+172) → `CManorLine::Concrete`（线→领地，无 IsServer 门）**
  `10`死亡禁锢 `11`招AI `12`隐身 `15`MusicID `16/17/18`条件型 `19`重生在友方 `20`=prop14（掉落数）。
- **`+372` = `CPlayerClient::IsAlive()`**（构造/入场景/`StartUp`=1；`CPlayer::Die`=0）；
  `CPlayer::OnSetPosition` 撞人判死要求目标"**不同领地(+292)** 且 **IsAlive(+372)**"，半径 = `GetSimple32Property(9)`。
- **`#3 CF2C_NotifyPlayerDestroy`** @`0x388330`：`killer!=0` → `KilledByPlayer + Die`（**动画/横幅**）；
  `killer==0` → `scene vfunc+232(DestroyPlayer)` + `CManor::RemovePlayer`（**清轨迹 + 领地**）。
- **`#17` 的 `+13` 是 valuation**（`InitRhythmID=0` / 线=`InitLineRhythmID=3`），**不是颜色** →
  乱填会复现"幽灵长条/假领地"（本轮已撤回 `#17` 用法）。
- **铁头口径**：magic7 `p1=2` 格、持续 **3s(lv1)/4.5s(lv5)** → 服务端判定距取 **3**（容错）。
  **测试姿势：先贴身、再开盾**。`/timescale 0.1` 慢速来回走 = 定位坐标类 bug 的关键手段。

## 2. 当前状态 / 未完事项（详见两端 `TODO.md`）

- ✅ 用户实测确认：固化 ✓、铁头击杀（**含死亡动画**）✓、出局横幅/清地/排行归 0 ✓、倒计时 ✓、水晶归属 ✓、拾取更精准 ✓。
- [ ] **jinengjiacheng（技能积分加成 HUD）**：元素属 `CRhythmWnd`（`This+10` = `"jinengjiacheng.wenzi"`；
  `This+13` 挂 `"jinengjiacheng.shuzifuhao"`；`OnCreated` @`0x3c34e4` 创建）。
  **先肉眼验证**：技能已改本机执行，这个 HUD 可能已经会亮；若仍不亮，再找写 `This+10/13` 的函数
  （候选 `CRhythmWnd::NotifyRhythm`/`UpdateNoticeBar`/`ClickRhythm`/`ShowValuationTips`）。
- [ ] **World 预备窗 + roster + MatchMode**（下一轮主项）：匹配预备窗/齐人锁局 + roster 一次交 Field；
  抽象 `MatchMode`（`scene_list.xml` 的 nRoomType/nLimitTime/人数/出生点/结算）。限时模式可中途进人。
  ▸ 用户需求："**匹配/入房进不去敌队**"（两人永远同队 A1/A2）→ 在 roster 加"**两队分边**"策略/开关，即可测真人互杀。
- [ ] 死代码清理（`ENEMY_TEAMS`/`LOCAL_MARK`/`MANOR_GRID`/服务端填充路径/`check_ai_kills`/`on_client_manor_cell`）；
  `C2F #5 ExitRoom` 未处理；KCP 小项（`srx_rto` 固定/重传字段）。
- [ ] `C2F #3`（"位置/时间同步"）语义待确认：采样 `03 c8 03 48 06 …`(=(60,100)) 看起来是位置，但当初直解 x 常为 0
  （另有来源）；现已**不用它更新 `last_px`**。
- [ ] Magic 10 死亡禁锢 / 11 影分身 / 绑定被动 1001-1012（官方未实装，暂缓）。

## 3. 运行 / 部署（本轮新增经验）

- 三服：version(HTTP **18080**) / world(TCP **15062**) / field(UDP **15063**)；命令见 `docs/server-startup.md`。
- **客户端 Lua 部署流程**（本轮确立，详见 `Re0_dedicated_client/CHANGELOG.md`）：
  源包 `/storage/emulated/0/MT2/mcp/re0_apks/`——**始终选用最后修改时间最新的包体**（CONTRIBUTING.md 要求）。
  当前最新：`re0_1.3.3_nat_killer.apk`（bop）/ `re0_1.3.3_nat_killer_bili.apk`（bili）；
  ⚠️ 旧包 `re0_1.3.3_territory_nat.apk`（及 `…_nat_bili.apk`）**已过时，勿再用**（会回归掉击杀归属等修复）。
  实装 `.r` = `[u32 len][Lua 文本]` → **等长替换**（CRLF→LF 腾空间）→ MT `edit_open/patch_bytes/edit_check/build`
  → `pm install -r` → 清对应对应缓存。
  ⚠️ **实测：`files/cache/http%…` 的 `.r` 不是运行时读取源**（改缓存后重启无效）→ **改 Lua 必须重打包 APK**。
- ⚠️ `adb root` 会**丢掉 8787 端口转发**（MT MCP 用）→ 重新 `adb forward tcp:8787 tcp:8787`。
- 日志：`Re0_dedicated_server/logs/<server>/`（`python -u` + logging 每条 flush；崩溃不丢，实测 BSOD 后完整）。
- 离线自测：`Re0_dedicated_server/server/selftest/`（`python -m server.selftest.smoke_field7`，23 例，不依赖网络/客户端）。
- 现场诊断小抄（均已在代码里）：`CONCRETE active oid= px= repo= move= nearest-enemy=`；
  `C2F #2 move raw=`；`C2F #3 pos-sync raw=`；`AI respawn oid=… at (…)`；`SOLIDIFY(Magic9) +N cells`。

## 4. 本轮提交（server `main`，新→旧）

`1a4cf6a` 出局清地(服务端) ｜ `1d4fc35` 铁头死亡动画+出局尸体销毁 ｜ `6aadceb` **last_px 根因** ｜
`0d6103c` 双源校验+诊断 ｜ `898bf1d` 判定距/水晶优先级/排行归0 ｜ `1b093e3` AI 死亡广播 ｜
`3fd36c5` 停用 #3 更新 last_px + 倒计时发剩余 ｜ `80ceddd` **#19 回发本机（固化根因）** ｜ `80e18a9` 服务端固化 ｜
`258d477` 铁头扩展 AI + 安全格重生 ｜ `0086781` 服务端铁头判死 ｜ `ad83af6` 强杀 + SELFOUT 去重 ｜
`2184bdf` **击杀归属** ｜ 更早：`78c43c9` Match 级灭队 · `68d037c` 成员级积分/结算 · `fe92f2c` 领地归属 ·
`c72a1d8` overlay 修复（另有多条 docs 提交）。
客户端：`b051f27` overlay killer 版 OnDie + 多份 docs；新包 `re0_1.3.3_nat_killer{,_bili}.apk` 已安装（20:03）。

## 6. 第 7 轮·续（2026-10-09，同日追加）

1. **服务端自建日志**（`b6a449a`）：`server/logging_setup.py` + 三服 `--log-file/--log-dir`
   （默认 `logs/<类型>/<类型>_yyyyMMdd_HHmmss.log`，stdout+文件即时 flush）；`server-startup.md` 已同步。
2. **`--team-split` 真人分边开关**（`870c2ab`）：默认同队（A1/A2）；开 → 一人一队（A1 vs B1，测真人互杀）。
3. **World 预备窗 + roster**（`2ee2da6`）：World 聚合 `MATCH_PREP_WINDOW=10s` → **同时**下发 `#4` +
   写 `saves/match_roster.json`（坑位→账号，策略 `_mm_policy_order()`）；Field 新局按名单分配坑位（缺失/过期回退）。
   **实机确认**：`#17 …当前 N 人` → `roster slots=…` → 两人同时收到 `#4` ✓。
4. **开局后不收人 + 无空位踢人提示**（`59764ea`）：Field 准入 = 名单内 / 本局进过 / 同账号重连 → 放行；
   否则 `#10 CNotifyFieldKick(0xA00E)` 拒绝（弃用"第二位顶替同队 AI"）；World 名额溢出 → `CNotifyKick(0xA00E)`。
   提示文本 = `string.txt: fuwuqibucunzai` → `dictionary/0.txt`（"玩家太多了，服务器已经爆满啦…"）。
   **注意**：两人要在**同一个 10s 预备窗**内开始匹配才会被配到一起；错过窗口者在 Field 侧会被判"无位置"并收到提示。

✔️ 本轮既有成果（0~5 节）不受影响。

## 5. 下次接手推荐顺序

1. **肉眼验证 jinengjiacheng HUD**（技能已本机执行）→ 不亮再深挖 `CRhythmWnd` 写点。
2. **World 预备窗 + roster（含"两队分边"开关）** → 可测真人互杀；随后 **`MatchMode`**（限时模式等）。
3. 杂项：死代码、`C2F #5 ExitRoom`、`C2F #3` 语义、KCP 小项。
