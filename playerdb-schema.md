# CPlayerDB 玩家存档块格式笔记

来源：`Lua/misc/ShellCommonLua/playerdata/CPlayerDB.lua`、`CPlayerDBMember.lua`、`CPlayerDBStruct.lua`
（文件头注明「come from c++ RoleProperty, don't alter」，即由 C++ 结构体自动生成，字段/偏移是权威值）。
压缩算法逆向自 `Gamma::CLuaBuffer::Compress/Uncompress`（`0x327438` / `0x327308`）。

---

## 0. 速览

* 整块存档 = **9668 字节**（`CPlayerDB:GetSize()`）。
* 前面 **540 字节全局头**（`0..539`，用途待确认，新号全 0 即可）。
* 之后是 **18 个 block**，每个 block 由构造函数里的 `offset2BufferStart` 定位；block 序号即 `m_nID = 0..17`。
* 每个 block 前 24 字节是**块头**（`GetSBlockDataSize() = 24`），网络同步**只传 `block[offset+24 .. offset+size)`**。
* 对数组型 block：`+24` 是 `u32 count`，`+28` 起是元素数组。
* 初始全量同步 → **zlib 压缩**；之后用 `#1 CNotifyPropertyChanged` 发增量。

---

## 1. Block 总表

| id | 类 | offset | size | 终点 | 说明 |
| --- | --- | ---: | ---: | ---: | --- |
| 0 | `CPlayerBaseData` | 540 | 353 | 893 | 基础属性（见 §2） |
| 1 | `CFirstEvent` | 893 | 156 | 1049 | `Data[32] u32` |
| 2 | `CHaveEquip` | 1049 | 540 | 1589 | `Data[256] u16` |
| 3 | `CHaveMusic` | 1589 | 2076 | 3665 | `Data[1024] u16` |
| 4 | `CSeasonStarNum` | 3665 | 172 | 3837 | `Data[36] u32` |
| 5 | `CGoldOnDay` | 3837 | 60 | 3897 | `Data[8] u32` |
| 6 | `CResource` | 3897 | 88 | 3985 | `Data[15] u32` |
| 7 | `CWorldPrizeID` | 3985 | 1052 | 5037 | `Data[256] u32` |
| 8 | `CRhythmNoticeBar` | 5037 | 128 | 5165 | `Data[100] u8` |
| 9 | `CDayCommendData` | 5165 | 828 | 5993 | `Data[100] u64` |
| 10 | `CBattleFaceData` | 5993 | 328 | 6321 | `Data[150] SBattleFace(2)` |
| 11 | `CTreasureBoxData` | 6321 | 112 | 6433 | `Data[6] STreasureBoxData(14)` |
| 12 | `CFragmentData` | 6433 | 2076 | 8509 | `Data[256] SFragmentData(8)` |
| 13 | `CPassiveSkill` | 8509 | 48 | 8557 | `Data[5] u32` |
| 14 | `CDBSkillData` | 8557 | 668 | 9225 | `Data[128] SDBSkillData(5)` |
| 15 | `CRaceScore` | 9225 | 172 | 9397 | `Data[36] u32` |
| 16 | `CRollActivity` | 9397 | 132 | 9529 | 见 §3 |
| 17 | `CSignInActivity` | 9529 | 139 | 9668 | 见 §3 |

数组型 block 统一布局：

```
+0   .. +23   块头（24B，客户端不接收，初始同步从 +24 开始）
+24          u32 count
+28 + i*stride  元素 i
```

---

## 2. `CPlayerBaseData`（block 0）字段

偏移相对 block 起点（即 `offset2BufferStart + 偏移`）。

| 偏移 | 大小 | 字段 | 类型 |
| ---: | ---: | --- | --- |
| 24 | 97 | Account | UTF-8 定长 |
| 121 | 22 | NickName | UTF-8 定长 |
| 143 | 4 | CreateTime | u32 |
| 147 | 4 | LoginTime | u32 |
| 151 | 4 | LogoutTime | u32 |
| 155 | 4 | BanChatTimeEnd | u32 |
| 159 | 2 | CurEquipID | u16 |
| 161 | 1 | CurTask | u8 |
| 162 | 4 | AllGameTime | u32 |
| 166 | 4 | AllGameScore | u32 |
| 170 | 4 | AllStar | i32 |
| 174 | 4 | RenameNum | u32 |
| 178 | 2 | CurHeadIcon | u16 |
| 180 | 4 | LadderStarChangeTime | u32 |
| 184 | 4 | StreakNum | u32 |
| 188 | 4 | ProtectScore | u32 |
| 192 | 1 | InitData | u8 |
| 193 | 1 | CurRhythmNoticeBarID | u8 |
| 194 | 4 | SkillID | u32 |
| 198 | 8 | RechargeID | u64 |
| 206 | 4 | BeCommendCount | u32 |
| 210 | 4 | Exp | u32 |
| 214 | 8 | EndlessGameScore | u64 |
| 222 | 8 | LimitGameScore | u64 |
| 230 | 8 | TeamGameScore | u64 |
| 238 | 4 | AccumulateCouldObtainGold | u32 |
| 242 | 4 | VipGetTime | u32 |
| 246 | 4 | VipEndTime | u32 |
| 250 | 4 | VipPrizeGetTime | u32 |
| 254 | 2 | EndlessStrikeOthersTipCount | u16 |
| 256 | 2 | EndlessMakeManorTipCount | u16 |
| 258 | 2 | EndlessStrikeSelfTipCount | u16 |
| 260 | 2 | EndlessDiedTipCount | u16 |
| 262 | 1 | FirstRaceNum | u8 |
| 263 | 1 | SecondRaceNum | u8 |
| 264 | 1 | GMQueryCountToday | u8 |
| 265 | 1 | GMNotSolveCount | u8 |
| 266 | 4 | GMAnswerID | u32 |
| 270 | 1 | Sex | u8 |
| 271 | 1 | Age | u8 |
| 272 | 1 | Constellation | u8 |
| 273 | 1 | Area | u8 |
| 274 | 76 | Signature | UTF-8 定长（`Char_Signature_Byte_Size = 75`） |
| 350 | 1 | TodayReportNum | u8 |
| 351 | 1 | FirstTeamRaceNum | u8 |
| 352 | 1 | SecondTeamRaceNum | u8 |

---

## 3. 非数组 block 字段

### `CRollActivity`（id 16，offset 9397）

| 偏移 | 大小 | 字段 |
| ---: | ---: | --- |
| 24 | 8 | AccountID u64 |
| 32 | 4 | RollType u32 |
| 36 | 4 | RollValue300 u32 |
| 40 | 4 | RollValue600 u32 |
| 44 | 4 | RollValue900 u32 |
| 48 | 4 | RollIndex count u32 |
| 52 | 4×20 | RollIndex[20] u32 |

### `CSignInActivity`（id 17，offset 9529）

| 偏移 | 大小 | 字段 |
| ---: | ---: | --- |
| 24 | 8 | AccountID u64 |
| 32 | 1 | SignIn u8 |
| 33 | 4 | SingleYearMonth count u32 |
| 37 | 4×12 | SingleYearMonth[12] u32 |
| 85 | 4 | DoubleYearMonth count u32 |
| 89 | 4×12 | DoubleYearMonth[12] u32 |

---

## 4. 子结构（`CPlayerDBStruct.lua`）

| 结构 | 大小 | 字段（偏移/大小/类型） |
| --- | ---: | --- |
| `SBattleFace` | 2 | 0/1/u8 BattleFaceID；1/1/u8 Used |
| `STreasureBoxData` | 14 | 0/4/u32 ID；4/4/u32 GetTime；8/4/u32 UnlockTime；12/1/u8 Status；13/1/u8 Type |
| `SFragmentData` | 8 | 0/4/u32 FragmentID；4/4/u32 Count |
| `SDBSkillData` | 5 | 0/2/u16 SkillID；2/2/u16 Level；4/1/u8 State |

---

## 5. 压缩：标准 zlib

`Gamma::CLuaBuffer::Compress`（`0x327438`）：
```c
deflateInit_(strm, 9, "1.2.2", sizeof(z_stream));   // level 9, 默认 windowBits=15
... deflate(strm, Z_FINISH) ...
```
`Gamma::CLuaBuffer::Uncompress`（`0x327308`）对应 `inflateInit_` + `inflate`。

→ 就是**标准 zlib 流**（2 字节头 + deflate + adler32）。Python：
```python
import zlib
compressed = zlib.compress(raw_player_db_block)   # level 9
raw = zlib.decompress(compressed)
```

> 注意：native 里另有一套 `Gamma::_do_compress` / `lzo_compress` / `lzo_decompress`（`0x280860/0x280b44/0x280bf8`）——那是 Gamma 自己的 LZO 变体，**不用于 `CLuaBuffer` 的 Compress/Uncompress**，别混用。

---

## 6. 初始全量同步格式（`ValidateResult` 里的 `playerData`）

服务端压缩前的明文（`CPlayerDBClient:InitFromCompress` 解析）：

```
u8   blockCount
repeat blockCount:
    u8   blockIndex
    u32  size
    byte[size] data        // 直接写到 buffer[ offset2BufferStart + 24 ]
```

* **data 从 block 的 `+24` 开始**，即跳过 24 字节块头；`size` 一般为 `blockSize - 24`。
* 解码端 `Uncompress()` 后从位置 0 读，故 `blockCount` 必须在最前。
* `nBlockDataHeadSize`（`ValidateResult +74`）通常就是 `24`，即 `GetSBlockDataSize()`。

**Python 伪代码**：
```python
SIZE = 9668
blocks = {  # id: (offset, size)
  0:(540,353), 1:(893,156), 2:(1049,540), 3:(1589,2076), 4:(3665,172),
  5:(3837,60), 6:(3897,88), 7:(3985,1052), 8:(5037,128), 9:(5165,828),
  10:(5993,328), 11:(6321,112), 12:(6433,2076), 13:(8509,48), 14:(8557,668),
  15:(9225,172), 16:(9397,132), 17:(9529,139),
}
buf = bytearray(SIZE)          # 新号全 0；填昵称等按 §2 偏移写
# 写入昵称示例： buf[540+121 : 540+121+len(name)] = name.encode()
out = bytearray([len(blocks)])
for bid,(off,size) in blocks.items():
    out += bytes([bid]) + (size-24).to_bytes(4,'little') + buf[off+24:off+size]
compressed = zlib.compress(bytes(out), 9)
```

---

## 7. 增量同步（服务端→客户端，Lua `#1 CNotifyPropertyChanged`）

```
u8  chunkType      // 0 = Char（当前唯一处理）
u16 blockIndex
u16 diffCount
repeat diffCount:
    u16 offset     // 相对 block 起点
    u16 size
    byte[size]
```
客户端把每个 `size` 字节写到 `buffer[ offset2BufferStart + offset ]`，并按 `m_aryMemberInfo` 派发事件（`CPlayerDBClient:UpdateFromServer`）。

## 8. 客户端上报（C2W）

`RegistCommitData(buffer, blockOffset)` 标记脏块，`g_App:CommitCharData(0/1)` 触发上报；具体网络包体由 native 生成（Lua 协议表里没有对应 C2W 条目）。**TODO**：在 `libShellClient.so` 里定位该上报函数（与 `RegistCommitData` 注册表相关），确认包体/消息 ID。
