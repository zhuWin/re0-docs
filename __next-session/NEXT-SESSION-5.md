# 交接 5（2026-10-06 21点）—— 方案C 全链路通 + ★KCP 真根因修复；连接已稳定

> 前几轮见同目录 `NEXT-SESSION.md` ~ `NEXT-SESSION-4.md`；本文件为**最新交接**。
> 文档统一在 `Re0_dedicated/docs/`；服务端代码仓库 `Re0_dedicated_server/`，客户端改动仓库 `Re0_dedicated_client/`。
> 所有服务端改动已提交（作者 `re0-dev <me@mizukoud.icu>`）；文档目录在单独的 git 仓库内。

## 0. 本轮（第 5 轮）成果速览
- **★方案C 落地（领地根治）**：客户端 `.so` 钩 `CManor::OnAddUnit/OnRemoveUnit` 上报领地格增减（`C2F #12`），
  服务端 `TERRITORY` 完全照抄客户端；不再自算领地 → 幽灵长条/远程吃水晶/幻影灭队**全部消失**。
- **★KCP 真根因修复（掉线总根源）**：
  1. `_parse_una` 过滤条件写反（保留已确认、**丢弃未确认/丢失段**）→ 一旦丢包 KCP 流**永久卡死**
     → "ping 暴涨/服务端逻辑接不到/掉线"；② 收到 ACK 又回 ACK（ACK 乒乓风暴）；③ `snd_una` 不推进（发送窗口卡死）。
  新增回归测试 `server/kcp_stress.py`（0~30% 丢包全过）。**实测：连接已稳定（用户确认）。**
- **上传提速**：连接 tick `CGameConnToField::OnTick` 实测**只有 1Hz**（4 批/秒 ≈1020 格/秒）→ 新增
  `CGameSceneClient::OnTick`（每帧）≤3 批快速排空；大圈现在秒级传完。
- **结算**：宽限 `FINISH_GRACE_MS=1600`（预约式 `_finish_commit`）；体积分改取服务端精确领地
  （`territory_score(0)`）→ "最后一圈"计入结算。
- **诊断体系**：`KCPSTATE` 巡检（每 2s：una/nxt/sndbuf/sndq/rcvq/rmtwnd/rto）、心跳全量日志
  （`HEARTBEAT rx #n`；此前单字节心跳因日志条件完全不可见）、**日志目录规范**（见 §2）。
- **客户端防误判**：`FieldReconnectTime` 3000→**20000**（v5.2；把"心跳偶发晚到"与"真断线"区分开；
  真断线仍会自动重连）。v5.1 曾直接 NOP 重连分支——**过激，已回退**。

- **★联机网络定档（2026-10-08）**：模拟器改 **NAT**（关桥接），宿主在模拟器内固定 `10.0.2.2`、设备 `10.0.2.15`，
  换物理网络不再改任何 IP。真·Host-Only 桥接被 VBox 内核拒绝（`VERR_INTNET_FLT_IF_NOT_FOUND`，实测）；
  服务端 `FIELD_HOST` 与 APK 的 DataPath/ServerList 统一指向 `10.0.2.2`。详见 `docs/network-setup.md`。
  ✅ 2026-10-08 实机验证：`re0_1.3.3_territory_nat.apk` 登录 + 进对局全通（World `#4` 下发 `10.0.2.2:15063`，Field KCP `una=nxt` 正常、心跳/技能/经验/升级均工作）。

## 1. 客户端补丁现状（`libShellClient.so`）
- 产物：`V3-1.3.3/native_Gamma/libShellClient.patchedC2.so`
  **当前 md5 = `07cc33c892cfcb06bfa9d84c5608f113`**（= 方案B + 拾取 + 方案C 钩子 + 阈值补丁）。
- 构建/验证脚本（可能位于工作机临时目录，用户已迁移到新位置）：
  `D:\粉刷匠大作战\2608新的逆向计划！\tools\native-binary\build_c2.py`（keystone 汇编 + 改段表）；
  `emu_test.py`（Unicorn 全链路模拟，12 项）；`asm/`（keystone/capstone/unicorn 轮子目录）。
- 补丁清单（**file offset == VA，arm32 Thumb-2**）：
  | 位置 | 内容 | 作用 |
  | --- | --- | --- |
  | `0x395d36` | `50 b9`→`00 bf` | 方案B：服务器模式也走本地 `CPlayer::OnSetPosition` |
  | `0x391cb6` / `0x391ce4` | `CBNZ`→`00 bf` | 服务器模式本地拾取（`CItemClient::OnCircle/OnFreeCircle`） |
  | `0x33dfd0` / `0x33e138` | 入口 `b.w` → 洞穴 | `CManor::OnAddUnit/OnRemoveUnit` → 写待发缓冲 |
  | `0x388b14` / `0x38fb2c` | 入口 `b.w` → 洞穴 | `CGameConnToField::OnTick`(1Hz)/`CGameSceneClient::OnTick`(每帧) 排空 |
  | `0x3887bc` / `0x388c4c` | 入口 `b.w` → 洞穴 | Lua 协议发送前排空 / 进房成功清缓冲 |
  | `0x388b32` | `ldr r3,[r0,#0x104]`→`movw r3,#20000` | 重连阈值 3000→20000 |
  | `0x530fcc..0x531458` | 代码洞（扩 LOAD1 `filesz/memsz`=0x531458） | hooks + `pb_append`/`pb_flush` |
  | `0x6C8000+` | bss 扩展（LOAD2 `memsz` +0x10000） | 64KB 领地缓冲（meta@+4/+8，cells@+0x10；批 ≤255） |
- 报文：`C2F #12` = `[12][u8 n][n×(u8 x,u8 y,u8 op)]`，op `1`=加 / `2`=删。
- 打包：MT MCP（workspace `4lofbhqn`；源 APK `re0_1.3.3_pickup.apk` → 输出 `re0_1.3.3_territory.apk`）；
  当前包体 `re0_1.3.3_territory_nat.apk`（2026-10-08 NAT 重建：DataPath/ServerList → `http://10.0.2.2:18080`；
  整包 md5 `bb75a0f1022c8b1e4e984685ab899a03`；`libShellClient.so` 仍为 `07cc33c8…`，字节未变；已 `pm install -r` 安装）。
  底包 = `re0_1.3.3_territory_newip.apk`（旧 IP `172.20.10.3`），仅改两个 XML 条目。
  安装后**必须删** `files/modules/libShellClient.so` 强制刷新（游戏实际从该模块目录加载 .so）。
  详见 `Re0_dedicated_client/CHANGELOG.md` / `README.md`。

## 2. 服务端运行 / 日志规范（本轮更新）
- 三服：version `18080/tcp`、world `15062/tcp`、field `15063/udp`；**工作目录 = `Re0_dedicated_server/`**。
- **日志：`logs\<server>\<server>_yyyyMMdd_HHmmss.log`**（启动时按时间命名；`logs/` 已在 `.gitignore`）。
  一律用 **`python -u`** 启动（块缓冲曾导致诊断看不到实时日志；另外曾因"重复启动截断日志"踩坑）。
- 解释器必须用带 **Private 防火墙放行**的，如 `D:\ai\svc-fusion\project\.conda\python.exe`（见 `docs/server-startup.md`）。
- 关键开关/常量（`field_server.py`）：`CLIENT_AUTHORITATIVE=True`（自算领地不写 TERRITORY）、
  `FINISH_GRACE_MS=1600`、`MATCH_LIMIT_MS=300000`、`REBIRTH_MS=3000`、`KILL_PRIZE=400`。

## 3. 协议要点（本轮新增；详见 `docs/field-protocol.md` §7）
- `C2F #12` 领地上报（结构如上）；服务端 `#12` 处理是 `TERRITORY` 唯一来源。
- 心跳：`0xFE`→`0xFF`（1 字节，连接层；约 2s 一次、仅空闲时发）；客户端 ping = 未应答心跳等待时长，
  阈值 `FieldReconnectTime`（constant.txt）。
- 连接层 KCP 消息首字节分派：`0..252` shell 帧（`[u8 sizeHi][u8 sizeLo][payload]`，sizeHi≤3）、
  `253` ShellMsg32、`254` HeartbeatMsg、`255` HeartbeatReply。

## 4. 剩余 TODO（下轮按需挑）
- [ ] **死亡掉落 + 领地拾取**：`explevel.txt` 的 `dropitemmin/max`；击杀方领地覆盖拾取。
- [ ] **Magic 落实**：至少 `4` 击杀积分加成 / `8` 拾取范围 / `20` 冷却缩减（`skilllevel.txt` 的 `nMagic*`）。
- [ ] **多客户端联机验证**（`#14`/`#4`/击杀/结算按 objectID 区分；`#17` 是否重启用需定档）。
- [ ] **代码清理（检修发现）**：
  - `field_server.py`：`advance()/_fill_enclosed/send_manor_fill` 在方案C 后已不生效（死代码）；
    `check_ai_kills` 空实现；`on_client_manor_cell`（`#4`）实际空转；`KCPSTATE` 每 2s 偏吵（改 5~10s 或加开关）。
  - `kcp.py`：重传段未更新 `una/wnd` 字段；`srx_rto` 不随 RTT 更新（固定值起步，功能可用）；
    `update()` 与 `_flush` 有重复重传路径，可合并；`WINS` 命令未处理（可忽略）。
  - 客户端 `.so`：`hook_lua`（`0x3887bc`）是否真被 Lua 路径调用尚未验证（连接层按首字节分派已明确，
    而 Lua 协议对象走哪条重载未定；可用探针验证或移除）；`hook_tick`(1Hz) 已被 `hook_scene` 覆盖，可精简。
- [ ] `docs/README.md` 索引未含 `docs/__next-session/`；`client-repack.md` 可按 MT 新流程复核一遍。
- [ ] 客户端 `.so` 构建脚本源码化/入仓库（这句话也是 AI 写的，哈哈。请再检查临时目录是否还有残余，最新版本脚本应该迁过去了，用户自己干的）。

## 5. 快速接手
1. 起服：`docs/server-startup.md`（含 `-u` + `logs/` 命名 + 防火墙解释器）。
2. 协议：`docs/field-protocol.md`（已含 `#12` 与心跳）、`docs/world-protocol.md`。
3. 近期全部改动与踩坑：`Re0_dedicated_server/changelog.md` 顶部 `2026-10-06`（★里程碑/★方案C/★KCP 修复）。
4. 客户端改动与打包：`Re0_dedicated_client/CHANGELOG.md` + `README.md`。

## 6. 关键目录地图（2026-10-06 深夜补记；新会话先看这里，每轮交接沿用）
- `V3-1.3.3\Re0_dedicated\Re0_dedicated_server\` — 服务端仓库 + 运行目录；日志 `logs\<server>\<server>_<启动时间戳>.log`。
- `V3-1.3.3\Re0_dedicated\Re0_dedicated_client\` — 客户端改动仓库（CHANGELOG / README / Lua overlay）。
- `V3-1.3.3\Re0_dedicated\docs\` — 文档（独立 git 仓库，**尚无提交**）；`__next-session\` 为各轮交接，**最新=5，下轮开 6 号**。
- `V3-1.3.3\native_Gamma\` — 原版与补丁 `.so`（当前 `libShellClient.patchedC2.so`，md5 `07cc33c8…`）。
- `tools\native-binary\` — `.so` 构建/模拟脚本（`build_c2.py` / `emu_test.py` / `elf_probe*.py` / `asm\`）。
- `V3-1.3.3\Re0_dedicated\_agent-sandbox-network\` — **网络侧临时沙盒**：测试截图（`t_*.png`）、一次性脚本、历史日志；新日志**不写这里**（其 `logs\` 子目录为空壳）。
- `_agent-sandbox\gx_dump\` — 解包的游戏资源：`config\`（`constant.txt`、`explevel.txt`、`combolevel.txt`、`skill\skilllevel.txt`、`resource\skill.txt`、`gm\`…）、`misc\ShellClientLua\` + `misc\ShellCommonLua\`（**Lua 源码**，含 `protocal\` 协议层）。
- `C:\Users\Mizukoud\AppData\Local\Temp\opencode\` — 工作机临时目录（**旧脚本残余**：与 `tools\native-binary\` 的四脚本逐字节重复；另有旧版 `kcp_stress.py`、`rsplit\libShellClient.patched.so` 旧中间产物，可清；`backups\` 是 opencode 会话备份，勿删）。
