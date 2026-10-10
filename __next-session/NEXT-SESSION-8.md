# 交接 8（2026-10-09）—— 对战规则收尾（击杀/对撞/表情）+ 表情客户端打包 + 崩溃定位结论

> 上一份见 `NEXT-SESSION-7.md`（已封存）。本轮（第 8 轮）**已完成**。
> 服务端仓库：`Re0_dedicated_server`；客户端仓库：`Re0_dedicated_client`；文档仓库：`docs`。所有改动均已提交（**未 push**）。
> ⚠️ **两端 `TODO.md` 本轮由用户大幅补充**（含后面聊天回合提到的需求，如**真人限时赛**）——**接手先通读 TODO**，本文只列主线。

## 0. 本轮主线成果（速览）

1. **匹配 / 准入**
   - 预备窗 + roster（`2ee2da6`）：World 聚合 `MATCH_PREP_WINDOW=10s` → **同时**下发 `#4` + 写 `saves/match_roster.json`；
     Field 新局按名单分配坑位。**实机确认**两人同时进场 ✓。
   - **开局后不收人**（`59764ea`）：Field 准入 = 名单内 / 本局进过 / 同账号重连 → 放行，否则 `#10 NotifyFieldKick` 拒绝
     （弃用"第二位顶替同队 AI"）；World 名额溢出 → `CNotifyKick`。**满员(6)提前关窗**（`0837908`）。
   - **踢人提示口径**（`b6bde3b`）：`CKickMsgConfig` = `config/login_err_msg.xml`（type **1..61** → desc=文本ID）；
     用 `43=eVRT_ServerOverload`；**World `CNotifyKick`=MessageBox（首选）**、Field `#10`=HideMsg 气泡+断线（兜底）。
2. **队伍归属 / 时钟**
   - `ctx_with_team()`（`aaa1ca4`）：真人存档 `SPlayerContex.SPC_TEAM_ID` 恒为 1（登录时未知分边）→ 颜色/排行榜全算 A 队；
     进场与**重生**（`15a8d9b`）都按实际坑位重写。
   - `epoch_ms()`：`field_state.json` 的 ts 用**完整 epoch**（`now_ms()` 是 32 位截断 → World 误判"空闲"）。
3. **击杀体系（服务端权威，全部经用户实测确认）**
   - **撞敌方轨迹线 → 线主死**（切割；`77bf8e8`）；**远端误杀修复**：轨迹**只沿"上一位置→当前位置"补格**，
     不再朝 `C2F #2` 的 target 预走（`81a4578`）。
   - **真人同格/对穿 → 双方同死**（互杀）：逐格 `_check_player_collide`（`f1b48f3`），且**对撞判定优先于撞线**
     （`c5593eb`，修"空地随机死一个"）。
   - **死亡两段式广播** `_kill_broadcast`（`58510b9`/`eee6387`）：Die（`killerID≠0`，死亡动画+横幅，**含击杀方**）
     → `DEATH_CLEAR_MS=700ms` 后补 `#3(id,0)`（destroy：清尸体/轨迹/领地）；`skip` 者不收。
   - **被灭队真人立即出局结算**（原来要等全场）；**唯一存活 = 完胜**（`settlement_type==2` 且未出局 → 强制 rank 1）。
   - 死亡/重生**清 `trail(_set)` + `_prev_cell`**（修"在敌人旁走就能杀"的**范围杀**）。
4. **对战表情（出场/击杀/死亡）**
   - Field：`SPlayerContex` 表情**按槽位**下发（`tblFaceID[i]=used?id:0`，原实现压缩排列 → 错位）；
   - World：`#45 BuyBattleFace`（回 `#50`）/ `#46 UseBattleFace`（**同类内独占**：`battleface.txt` 的 `nKind`
     1=出场/2=击杀/3=死亡；旧实现全局独占 → "商城设置不对"）+ `#1 NotifyPropertyChanged(block 10)` 回推整块
     （客户端 `UpdateFromServer` 刷新）。
   - 客户端：overlay `CWndBattleFaceItem:OnClickUse` 本地同步（可选，`#1` 已能刷新）；**等长回封** `.r` →
     MT 打包签名 → 安装 `re0_1.3.3_face{,_bili}.apk` + 清缓存。**用户实测表情正常 ✓**。
5. **工程**
   - 自建日志 `logging_setup`（`b6a449a`）；离线自测 `server/selftest/`（**30 例**，`python -m server.selftest.smoke_field7`）。
   - **MT MCP 可用 HTTP JSON-RPC 直连**：`http://127.0.0.1:8787/mcp`（需 `adb forward tcp:8787 tcp:8787`）。
   - 按 CONTRIBUTING 修正客户端打包流程（见 §3）。
   - **重合崩溃定位结论**：崩溃 PC 落在 **Houdini（ARM→x86）翻译缓存**（匿名段，不在 tombstone 映射表内），
     IDB 无法直接符号化（详见 §1 与 `TODO.md`）。

## 1. 关键机制（本轮逆向/实证，务必记住）

- **轨迹/对撞规则（用户确认）**：
  ① 撞**敌方**轨迹线 → **线主死**（击杀归撞线者，即"切割"）；② 两真人**同格/对穿** → **双方同死**（互杀）；
  ③ 两者同格同时成立时 **对撞优先**——因为对方"当前格"必然也在其 `trail_set` 里（`advance` 把当前格也入轨迹）。
- **`C2F #2` 再确认**：`pos`=**当前格**、`target`=**滑动目标（还没到）** → 服务端轨迹只能沿"上一位置→当前位置"补格；
  朝 target 预走会凭空生成"幽灵轨迹格" → 远端撞线误杀。
- **`#3` 两分支**：`killerID≠0` → `KilledByPlayer+Die`（**只有动画**）；`killerID==0` → `DestroyPlayer+CManor::RemovePlayer`
  （**唯一**清轨迹/领地）。要"动画 + 清线"就**两段式**。
- **小地形/位置**：`last_px` 只信 `C2F #2` 的 pos；`C2F #3` 仍未解码（勿用）。
- **对战表情**：`CBattleFaceData` @5993（`{u8 id,u8 used}[150]`，u32 条数 @+24，条目 @+28，每 2B）；
  客户端 ctx `tblFaceID[i]=used?id:0`（**槽位=条目序号**，不能压缩）；`battleface.txt` 有 `nKind`（1/2/3）→ 同类独占；
  W2C `#50 CAnswerBuyBattleFace(index,result,cause)`（result 100=货币不足）；`#1 NotifyPropertyChanged` 的
  `UpdateFromServer(Buffer, blockIndex, diffCount)` 可刷新客户端 DB（**任何存档块都能这样回推**，不止表情）。
- **World↔Field 落盘时间戳**：必须 **epoch 毫秒**（`now_ms()` 带 `&0xFFFFFFFF`，是内部计时用）。
- **MT MCP（HTTP）**：`initialize → tools/list → tools/call`；工具名与本仓库旧文档不同，常用：
  `mt_apk_workspace_open / mt_apk_session_create / mt_apk_copy_entry(local_to_edit_session, zip_entry:…) /
  mt_apk_session_check(runBuildChecks) / mt_apk_build(sign=true) / mt_apk_read_signature / mt_file_*`。
  返回体是 `{"ok":true,"data":{…}}`（不是裸 JSON-RPC result）。
- **崩溃符号化（重合崩溃）**：`tombstone_15` 解析出 3134 个映射，崩溃 PC `d9bec823` **不在任何映射段**；
  maps 含整套 `/system/lib/arm/nb/…` → 本模拟器用 **Intel Houdini 翻译**（ARM 库跑在 x86 上）→ 崩溃点在
  **翻译缓存**。路线：① 真 ARM 设备复现（PC 会落在 `libShellClient.so`，IDB 可查）；② Houdini code-cache 映射；
  ③ 客户端补丁/服务端规避（当前已由"撞线/对撞击杀"先行规避，旧复现路径失效）。

## 2. 当前状态 / 未完事项

> **以两端 `TODO.md` 为准**（用户本轮大幅补充，尤其"真人限时赛"的完整规格在服务端 TODO 顶部）。
> 这里只列主线：

- [ ] **真人限时赛（nRoomType=1）**：无匹配队列、立刻进 Field、未满可续进真人、AI 渐增到满、不同倒计时；
  **现状**：开限时赛会进团战匹配并实际打团战（nRoomType=2）。见服务端 TODO 详细条目。
- [ ] **jinengjiacheng 技能加成 HUD**：先肉眼验证（技能已本机执行）→ 不亮再深挖 `CRhythmWnd` 写点。
- [ ] **重合崩溃符号化**（§1 三条路线）。
- [ ] 杂项：死代码清理、`C2F #5 ExitRoom`、`C2F #3` 语义、KCP 小项、`MatchMode` 抽象。
- [ ] （客户端）`.so` 钩子只上报"本机玩家产生"的格（精确归属 + 省一半 `C2F #12`）；Magic10/11/绑定被动暂缓。

## 3. 运行 / 部署（本轮新增经验）

- 三服：version(HTTP **18080**) / world(TCP **15062**) / field(UDP **15063**)；命令见 `docs/server-startup.md`。
- 日志：`Re0_dedicated_server/logs/<类型>/`（自建日志，stdout+文件即时 flush）。
- 自测：`python -m server.selftest.smoke_field7`（**30 例**，离线）。
- **客户端打包（严格按 CONTRIBUTING）**：
  1. **源包 = `/storage/emulated/0/MT2/mcp/re0_apks/` 里最后修改时间最新的 APK**（当前最新：
     `re0_1.3.3_face.apk` / `re0_1.3.3_face_bili.apk`；上一版 `…_nat_killer{,_bili}.apk` 仅作历史）；
  2. `.r` = `[u32 len][payload]`（可为**多记录容器**，如 `ui_battleface/223a4a58….r` = CWndBattleFaceItem + CWndBuyBattleFace）；
     打包用 `Gamma引擎相关/gamma_formats.py`（`parse_package`/`build_package`）；
  3. **filelist 记该 `.r` 的文件字节数**（`assets/filelist_1.3.3.4.7.r`；col2 是网络压缩字节数，与我们无关）→
     **等长回封**（不足用尾部 `--` 注释填充；HACKHACK 注明）；脚本样例：`Re0_dedicated_client/build/make_ui_battleface_r.py`；
  4. MT MCP（§1 的 HTTP 用法）：`workspace_open(最新包, temporary=false)` → `session_create` → `copy_entry` →
     `session_check(passed)` → `build(sign=true)`；产物应**大小一致 + cert `a40da80a…` + 仅目标 entry 变化**；
     复制进 `re0_apks/`；
  5. `adb shell pm install -r <设备路径>`（`adb install` 只吃**主机**路径！）+ **删对应缓存**
     （`Android/data/<pkg>/files/cache/*<hash>*`）。
  6. 妥协代码按约定标 `HACKHACK yyMMddHHmm <提交者名称>`。
- ⚠️ `adb root` 会**丢掉 8787 端口转发**（MT MCP）→ 重新 `adb forward tcp:8787 tcp:8787`（已复位）。

## 4. 本轮提交（server `main`，新→旧；client/docs 另列）

- **server（第 8 轮）**：`c5593eb` 对撞优先于撞线 ｜ `99b54fb` **对战表情（Field 槽位/World #45#46/#1 回推）** ｜
  `0837908` 满员提前关窗 ｜ `eee6387` 技能击杀两段式 ｜ `f1b48f3` 同格/对穿逐格判定 ｜ `58510b9` 击杀两段式+同格对撞 ｜
  `81a4578` 撞线远端误杀 ｜ `15a8d9b` 重生归属/清轨迹/灭队结算/完胜 ｜ `77bf8e8` 击杀清线+撞线击杀 ｜
  `aaa1ca4` 队伍归属+时钟+自测归位 ｜ `b6bde3b` 踢人提示修正 ｜ `59764ea` 开局后不收人+踢人 ｜ `2ee2da6` 预备窗+roster ｜
  `870c2ab` team-split ｜ `b6a449a` 自建日志；另有 docs/TODO 提交（含用户 `26f266f`/`ddaf5b8`/`42c305f`）。
- **client**：`e12e30d` 表情 overlay + `build/make_ui_battleface_r.py` + 回封产物 + 文档；
  APK：`re0_1.3.3_face{,_bili}.apk`（已安装、已清缓存）。
- **docs**：`f7a882b`（NEXT-SESSION-7 最新 APK 更正 + 自测路径）等。

## 5b. 2026-10-10 续（对撞优先级 + 限时赛/FFA 首版 + 首测问题）

1. **空地对撞"随机死一个"修复**（`c5593eb`）：逐格判定里**对撞优先于撞线**——撞人踩到的"对方当前格"必然也在其
   `trail_set`，先判撞线只会杀线主。自测 case30 断言该顺序。
2. **限时赛 / FFA（nRoomType=1）首版**（`485dfcd`）：
   - World：按连接 `CCreateTeam.nType` 分派；`eMRT_Limit(0)` → 写 `saves/field_mode.json{mode:1}` + **立刻** `#17`+`#4`
     （**无匹配队列/无预备窗**）；`eMRT_Team(1)` → 原预备窗+roster（并写 `{mode:0}`）。
   - Field `_apply_mode()`：限时=**10 人各自一方**（`colourtable.txt` 取色、10 出生点、`SLOT_TEAM[i]=i-1`、
     `TEAM_HALF=2` 每人 5×5〔二测改〕）、**240s**、**随时可进满 10 才拒**、真人顶替占位 AI、**AI 渐增**
     （`_limit_ai_ramp` 按 `scene_list.xml` aiconfig 时间线，上限 9）、`eval_teams_out` 不判灭队、结算按**个人名次**。
3. **首测修复**（`485dfcd` 后追加；部分已被二测推翻）：`LIMIT_COLORS` 重排（不先用团战 1/3/7）；
   ~~初始领地 1 格~~ → 二测改 **5×5**；~~限时赛对真人不发延迟 destroy（`HACKHACK 2610101000`）~~ → 二测**撤销**：
   根因是缺"重生建领地"，死亡本应清地。二测修复见 §5b-4 与 changelog 同日条目。
4. **首测问题（2026-10-10 二测已处置，待复测）**：
   - [x] **重生无初始领地**（二测核心）→ 死亡=领地消除（恢复两段式 destroy + 服务端 `clear_manor_cells()`）；
     重生=`create_initial_territory()` 在出生点新建 **5×5**（一条 `#17`，`size=80`）+ 无空地→出局（`#16`+结算）；
     AI 同口径；迟到者补旗。**`#17` 参数已 IDA 复核**：+13=valuation（不是颜色）/ +17=新建 manor 的颜色 /
     size 语义（详见 changelog 同日条目）。
   - [x] **初始领地** → 每人 **5×5**（`TEAM_HALF=2`；上一版 1 格为误改）。
   - [x] **AI 名称** → `AI_<第几位>_<nID>`（带上了 aiconfig nID；客户端是否自建 AI 仍待观察）。
   - [~] **新进场者 ↔ 在场者**：二测"首次进局双方领地/轨迹线正常"；迟到者补旗已加；**轨迹线同步仍未做**
     （协议无轨迹同步）。
   - [ ] **重生后的真人攻击第二个真人 → 双方客户端崩溃**：二测未复现/未测（待复测；复现抓 `adb logcat -b crash`）。
   - [ ] 团战侧**未回归测试**（`--team-split` 应只影响 nRoomType=2 —— 已确认：World 只在团战路径用 roster 策略、
     Field `_apply_mode(MODE_LIMIT)` 覆盖占坑顺序）；`nRoomType=8/10`（私人团战/团战赛事）需预留"World 定队+成员"。
   - [x] 二测另确认：倒计时结算正常、空地正面对撞双方同死（§5b-1 实机闭环）。

## 5. 下次接手推荐顺序

1. **限时赛/FFA 复测（最高优先，见 §5b-4）**：① 重生后 **5×5 初始领地**是否出现、能否继续圈地；
   ② 出局条件（重生无空地）；③ AI 名显示；④ 崩溃是否复现（复现抓 `adb logcat -b crash`）；
   ⑤ 轨迹线同步方案（若需要）。
2. **团战回归**：确认 `--team-split` 只影响 nRoomType=2（已确认代码路径），并复测团战全流程未回归。
3. 其余：`jinengjiacheng` HUD 肉眼验证；`C2F #5 ExitRoom`；`C2F #3` 语义；死代码清理；KCP 小项；
   `nRoomType=8/10` 预留（World 定队+成员 → roster 带 team_id）。
4. 重合崩溃（团队战那类）：有真 ARM 环境再复现（否则保持"已由对撞击杀规避"的现状）。
