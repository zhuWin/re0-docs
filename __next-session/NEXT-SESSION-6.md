# 交接 6（2026-10-08）—— 多真人同场打通 + 代码审查/收尾（★本轮已收尾，非草稿）

> 前几轮见同目录 `NEXT-SESSION.md` ~ `NEXT-SESSION-5.md`。本轮（第 6 轮）**已完成**。
> 服务端仓库：`V3-1.3.3/Re0_dedicated/Re0_dedicated_server`（所有改动已提交，未 push）。

## 0. 本轮成果速览

1. **网络定档 MuMu NAT**（用户主导）：宿主在模拟器里固定 `10.0.2.2`（↔ 宿主 `127.0.0.1`），
   换 Wi-Fi/热点不用改配置；`--public-host/--world-host/--field-host = 10.0.2.2`；
   MT MCP 走 `adb forward tcp:8787 tcp:8787` + `http://127.0.0.1:8787/mcp`。见 `docs/network-setup.md`。
   APK：`re0_1.3.3_territory_nat.apk`（MT Home `re0_apks/`），`.so` 补丁链 md5 `07cc33c8…`。
2. **死亡掉落 + 服务端拾取**：击杀掉 `dropitemmin..max`（`#8`，ids=对象ID、positions=格坐标、外观=经验盒）；
   拾取 = 距离 ≤`PickRange` 或**领地覆盖** → `#9` + `#23 prop0` 兜底。实机通过。
3. **Magic 引擎**：解析 `skilllevel.txt`（cd + `nMagic1..6(ID,Time,P1..P4)`）；主动技能限时 buff、被动常驻；
   服务端效果 4/5/6（分数万分比）、8（拾取范围 px/16）、14（掉落数）、20（冷缩）、15/16/17/18（条件型）。
   `RE0_TEST_PASSIVES` / `RE0_MUSIC_TYPE` 测试开关。
4. **被动技能修复**：World `#71` 可**取消**（toggle）；ctx 补全 5 槽 + 等级；**上限对齐官方 = 3**
   （`constant.txt PassvieSkillNum=3`；客户端 `Max_Passive_Skill_Num=5` 只是数据槽位，逻辑只遍历前 3）。
5. **音乐链路（真实来源）**：客户端登录/换曲发 `C2W_SetMusic(#10, i16 nMusicID)`（如 293/133）；
   World 存 `ACCOUNT_MUSIC` → 写 ctx `musicID(+16)`（观战音乐位不再空）；Field 用 `music.txt` 的 **kind 集合**
   判 Magic 15（等价 `CMusicConfig::IsTheKind`）。实测：293(kind=0;3 古典) → 103 生效、106 正确忽略。
6. **账号/UID**：World 按 SDK account 分配**唯一 UID**（数字账号取数值；非数字顺序分配+持久化 `account_uids.json`）。
7. **★多真人同场（打通）**：
   - **`Match` 容器**（全局 `MATCH`）：领地/AI 死表/掉落/水晶/真人表/开始时间都收拢；旧全局以同对象别名兼容。
   - **槽位表**：`SLOT_TEAM/SLOT_IDX`（1/4=A、2/5=B、3/6=C）；`REAL_SLOT_ORDER=(1,4,2,5,3,6)` **同队优先**；
     未占用的坑位补**占位 AI**（**不许有空洞**！B1/C1 缺失会让客户端卡死/排行榜只剩一队）。
   - **会话按 `(conv, addr)` 索引**（关键！两个客户端 **KCP conv 相同**、NAT 下源 IP 都是 `127.0.0.1`，
     仅端口不同；只按 conv 索引会互抢回包地址 → 双双重连）。
   - 重连（新端口=新会话）**按账号复用坑位**；**空闲 30s 回收**会话（清 `MATCH.reals`，无真人则 `started=False`）。
   - 后加入者不重置对局、**双向补发 `#2`**；迟到者 `#1` 用**当前领地**。
   - 排行榜改 **Match 级唯一权威广播**（原来两会话各发一份互相覆盖）；`director_id` 必须传**队伍ID**
     （传对象ID 时第二人"我的积分"显示哨兵 99999999）。
   - **移动同步**：`#4 NotifyPlayerMoveTo` 每次 `C2F #2` **按轴向整段**发（编码支持 b2=N 格），
     方向位 `0x00下/0x40右/0x80上/0xC0左`（负向用 `4095≡-1`）；**同时带上客户端上报的 `this+56` 速度**。
     逐格发 + speed=0 会让对方"瞬移到边缘"。
   - **真人死亡同步**：`@SELFOUT` → 向其他人广播 `#3(oid, killer)`；`killer=0` 是"直接销毁"（无动画），
     **`killer=0xFF` 走 `KilledByPlayer+Die`（有死亡动画）**；重生再 `#2` 重建（先销毁后重建，避免同 oid 重复创建崩溃）。
   - **AI 击杀 Match 级去重**（`MATCH.ai_dead_until`）：每个客户端都会本地杀 AI 并各自 `@ENEMYOUT`，
     只认**第一次**上报，否则两边都把同一 AI 记成"自己击杀"；AI 重生向**所有**会话广播。
   - 死亡期间**不拾取**（否则尸体会吃掉自己掉的宝石）；对局倒计时/结算改 **Match 级统一**（避免倒计时不同/单独结算）。

## 1. 当前架构速记

- Field = **方案B**（客户端本地圈地）+ **方案C**（`C2F #12` 领地上报，服务端照抄）；计分 = 面积(服务端领地) + 击杀(400×加成) + 连击。
- 关键消息：`#1` 进房 / `#2` 玩家创建 / `#3` 玩家销毁（killer=0→DestroyPlayer+清轨迹；≠0→KilledByPlayer+Die）/
  `#4` 移动（轴向+速度）/ `#5` 停止 / `#8` 掉落 / `#9` 拾取 / `#11` 本机数据 / `#14` 排行榜(条目键=队伍ID) /
  `#17` 领地填充（默认关）/ `#19/#20` 技能 / `#23` 属性 / `#25/#26` 水晶 / `#27` 结算（World 轮询文件下发）。
- config：`skill/skilllevel.txt`、`resource/skill.txt`、`music.txt`（含 kind）、`constant.txt`、`explevel.txt`、
  `scene_list.xml`（`nRoomType`、`nLimitTime`、三队颜色/宽度…）。
- `docs/skill-tables.md`：**真 ID ↔ 名称 ↔ Magic 全表**（注意 xlsx 主动页是 nSort 顺序，行号≠ID）。

## 2. ★代码审查发现 / TODO（下一轮的路线图）

### 2.1 明确的死代码（清理即可，风险低）
- [`ENEMY_TEAMS` / `LOCAL_MARK`] 已无引用（定义残留）。
- [`self.dead_until` / `_respawn_ai`] 已被 `MATCH.ai_dead_until` + 主循环广播式重生取代。
- [`check_ai_kills`（空实现）+ `on_client_manor_cell`] 方案C 后空转。
- [`MANOR_GRID`、`SEND_MANOR_FILL=False` + `send_manor_fill` + `_fill_enclosed` 服务端填充路径] 仅剩分数用途，
  可整体标注 deprecated。
- [`C2F #5 ExitRoom` **完全未处理**] 客户端正常退出不会清会话（目前靠 30s 空闲回收）。→ 建议处理。

### 2.2 多端逻辑的正确性问题（按优先级）
1. **灭队/胜负仍是 per-session**（`teams_out`/`_finish_match` 在会话上）：
   实测"全歼只对一方结算、出局队成员又重生且没领地"。→ 抬到 **Match 级**：
   `MATCH.teams_out` + "只剩一队存活 → 给**所有**会话结算"；出局队伍**不再重生**；并让"3 秒内全队死亡"用 Match 级死亡表。
2. **击杀归属缺失**：`@SELFOUT`/`@ENEMYOUT` 都没有 killer。客户端 Lua `OnDie(Killer, bIsCollide)` 本来带 Killer →
   下一步把 killer 的 objectID 放进 `@SELFOUT <oid>`（overlay 改动 + 重新打包），服务端广播 `#3(victim, killer)`，
   击杀方走 `KilledByPlayer`（计分/横幅）。**这同时是"铜墙铁壁打不死人"的正解**（铁头=客户端碰撞击杀，需受害方判死上报）。
3. **队友共享领地 → 水晶归属**：实测"圈地拾取的经验宝石被同队某一个人全抢"（`check_exp_pickup` 的 `_mine` 覆盖判定
   在**迭代顺序**上谁先谁得）。→ 需定规则：**最近者优先**/轮转/按贡献，或只允许"圈地者"。
4. **同队多真人时队伍分数聚合**：`broadcast_score`/结算只取该队**第一个**真人会话的分（另一个会话的击杀/连击被忽略）。
   → 需要按队伍聚合（或用 lead 会话，明确规则）。
5. **真人死亡后"A1 假人夺舍"未查明**（一次现场）：怀疑重生 `#2` 与占位/AI 重生时序，或会话被空闲回收后重进抢槽。
   下次复现时抓 field 日志时间线（`#3`/重生 `#2`/`new session`）定位。
6. **重进回到旧对局**：与"倒计时不同、先结算方还在局中"同源；本轮已统一倒计时。若仍复现，加判定
   "该账号上一局已 finished → 下次进场必为新局"。
7. **结算名单占位名**：`_finish_commit` 的 `teams/labels` 仍是 `TEAM_NAMES` 占位名（只有自己替换真名）。
   → 按 `MATCH.reals` 填真实账号名/头像/皮肤/分数。
8. **KCP 小项**：`srx_rto` 固定（不随 RTT 估算）；重传段未更新 `una/wnd` 字段；`update()` 与 `_flush` 重传路径重复。

### 2.3 为"不同模式"（scene_list.xml `nRoomType`）做准备
- 现在**只实现了团战**（3 队 ×2 人，出生点/颜色/时长 `MATCH_LIMIT_MS=300000` 全部写死）。
- 建议抽象 **`MatchMode`**：从 `scene_list.xml` 读 `nRoomType / nLimitTime / nManorWidth / colors / 玩家数上限 /
  出生点表 / 结算条件`；`Match` 只拿 `mode` 参数。限时模式（10 人可中途加入）与团战（预备窗后锁定）行为不同，
  需要 **World 侧匹配队列**（预备窗/齐人/锁定）+ 把 **roster** 一次交给 Field。
- World 现状：`#19` 立即回 `#17`，2 秒后推 `#4 CFieldInfo`（早于客户端 10s 匹配窗）→ 两个客户端先后进场。
  → TODO：预备窗内聚合请求，窗口结束/齐人后**统一下发** `#4` 并把 roster（UID/队/objectID）传给 Field（文件或 W2F），
  Field 一次按名单建场（**不再需要"后加入+顶替"**，也就没有假人夺舍/名单空洞问题）。

### 2.4 其余功能 TODO
- **Magic 9 固化**：施法者自己不显示（另一方视角正常且**随节奏跳动**——该线索为将来回过头看方案A服务端领地实现预留，目前重要性未知）。
  可服务端把该技能产生的格子用 `#17` 回发施法者，或客户端补丁。
- Magic 7 铁头（随击杀归属一并做）、10 死亡禁锢、11 影分身（官方未实装，暂缓）、12 隐身（跨端实测 OK）。
- 绑定被动 1001-1012（数据齐全，官方未实装，是否启用待定）。
- 文档：`docs/README.md` 索引未含 `__next-session/`；`field-protocol.md` 已补 §6.8/§6.10，尚需补 #3/#4/#5 语义。

## 3. 关键路径 / 运行

- 服务端 + 运行目录：`V3-1.3.3\Re0_dedicated\Re0_dedicated_server`（`logs\<server>\<server>_<时间>.log`；`python -u`）。
- 三服启动参数（NAT）：version `--public-host/--world-host 10.0.2.2`；world `--field-host 10.0.2.2`；field 绑 `0.0.0.0`。
- 文档：`V3-1.3.3\Re0_dedicated\docs`（`network-setup.md`、`server-startup.md`、`field-protocol.md`、
  **`skill-tables.md`**、`client-repack.md`、`playerdb-schema.md`、`world-protocol.md`、`__next-session/`）。
- 客户端改动仓库：`V3-1.3.3\Re0_dedicated\Re0_dedicated_client`（CHANGELOG / README / overlay）。
- 解包资源：`_agent-sandbox\gx_dump\`；逆向：IDA db = `V3-1.3.3\native_Gamma\libShellClient.so`。
- 临时沙盒：`V3-1.3.3\Re0_dedicated\_agent-sandbox-network`。

## 4. 本轮提交（`main`，按时间）

`54209da` 掉落位置修复 ｜ `99d001b` 死亡掉落+拾取 ｜ `ecef3e2`/`a616a48` changelog ｜
`9d2f863` Magic 引擎 ｜ `b234a4e` changelog ｜ `a3feed5` 被动修复 ｜ `1d70fef` changelog ｜
`8cf0ca4` 账号/UID ｜ `2177938` changelog ｜ `858246d` 被动上限=3 ｜ `3679c93` 音乐链路 ｜ `0f43aed` changelog ｜
`bc652da` 多真人第1步(Match) ｜ `9d2d4be` changelog ｜ `0f0b939` 修名单空洞 ｜ `31b3abf` changelog ｜
`9fceac9` 会话(conv,addr) ｜ `8fa9746` changelog ｜ `41f390d` #4 编码 ｜ `a463034` changelog ｜
`e1b0618` #4 轴向整段+速度 ｜ `39c7a5d` changelog ｜ `b8189bb` 排行榜权威+同队优先 ｜
`00ba84b` 死亡同步 #3 ｜ `adc948d` changelog ｜ `ed3a78a` 三修(动画/掉落/去重) ｜ `27a4a1a` changelog ｜
`27691dc` 死人不拾取+统一倒计时 ｜ `2f54bd2` director_id=队伍ID。

## 5. 下次接手的推荐顺序

1. **Match 级灭队/结算**（§2.2-1）——一次解决"出局/全歼/重生/结算只给一方"。
2. **击杀归属**（§2.2-2，含客户端 Lua overlay + 重打包）——修铁头击杀/真人互杀计分与横幅。
3. **水晶归属规则**（§2.2-3）+ 同队分数聚合（§2.2-4）。
4. **World 预备窗 + roster**（§2.3）→ 稳定多端；随后 **MatchMode 抽象** → 限时模式。
5. 多轮 AI 造就的 AI slop 死代码清理（§2.1）与结算名单真实化（§2.2-7）。
