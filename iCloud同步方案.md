# WorkClocks iOS / macOS 通过 iCloud Drive 自动同步 —— 技术方案

> 状态：方案待确认（未改动任何代码）
> 日期：2026-12-09
> 范围：仅 iOS 与 macOS 两端；Android 不参与本方案（见「边界」）
> 已确认的选择：① 先出方案文档；② iCloud Drive 文件同步；③ 计时状态同步并支持接续；④ **仅同一 Apple ID 下同步，跨账号严格隔离**

---

## 1. 目标与结论摘要

让 iOS 与 macOS 用**同一个 Apple ID** 登录时，工时设置、逐日账本、请假、无偿打工黄框数据自动保持一致；并在一台设备正在计时、另一台设备可以**接管同一次计时**继续，且不重复计工时。**不同 Apple ID 之间完全隔离、互不同步**——这是 iCloud 的固有属性（见 7.5），无需额外服务端逻辑。

实现路径：两端共用一个**显式声明的 iCloud 容器**，容器内放一份结构化 JSON（`WorkClocksData.json`）。所有写入走 `NSFileCoordinator` 协调，远端变化用 `NSMetadataQuery` 监听，合并时**按记录粒度**而非整文件覆盖；计时会话引入「所有权 + 租约 + 接管」机制保证任意时刻只有一台设备是计时权威。

一句话架构：

```
iOS App ┐
        ├─ (NSFileCoordinator + 合并) ─ iCloud 容器 / Documents/WorkClocksData.json ─ (NSMetadataQuery 监听) ─┐
macOS App ┘                                                                                                  ├─ 同一份数据
iPhone Widget ─ 读 App Group 本地镜像（主 App 同步后回写镜像）──────────────────────────────────────────────┘
```

---

## 2. 现状分析（为什么不能只靠现有功能）

| 项 | iOS | macOS | 说明 |
| --- | --- | --- | --- |
| Bundle ID | `com.nickallendev.workclocks.ios` | `com.nickallendev.workclocks` | 两个不同 App ID，默认 iCloud 容器也不同，必须显式共享容器 |
| App Group | `group.com.nickallendev.workclocks` | `YOUR_TEAM_ID.group.com.nickallendev.workprice` | 跨平台不通，App Group 只能用于本机主 App ↔ Widget |
| 本地存储 | `UserDefaults(suiteName:)` + 组内 `settings.json`/`state.json` | 同构 | 两端 `WorkClockCore.swift` 除 App Group ID 外逐字一致，Codable 格式天然互认 |
| 现有文档功能 | `WorkDocumentVault`：用户选文件夹（可 iCloud Drive），写 `WorkClocksData.json`，30s 节流自动备份 | 同构 | **单向**：只在「本地为空」时自动恢复（`autoRestoreIfNeeded`），从不主动拉取远端更新 → 不能当双向同步用 |
| 需同步的数据 | `workSettings.v2`、`workState.v1`、`workDays.v1`、`workLeaves.v1`、`workAutoStart.v1`、节假日导入 | 同构 | 详见第 4 节 |

结论：现有 `WorkDocumentVault` 是「备份/灾难恢复」，可复用其**文件格式与编解码代码**，但要新做一层**双向同步引擎**，并扩展格式以支持按记录合并与会话所有权。

---

## 3. 总体架构

分四层，职责清晰、可逐层验收：

1. **配置层**：Apple Developer 后台开启 iCloud、创建共享容器；两端 entitlements（主 App + Widget）声明容器；签名时注入 entitlements。
2. **同步引擎 `WorkCloudSync`（新增，两端共用同一份 Swift 文件）**：
   - 定位容器文件、确保下载（`NSMetadataQuery` / `startDownloadingUbiquitousItem`）
   - 读/写用 `NSFileCoordinator` 协调（防本机主 App 与 Widget 并发写）
   - 合并：`SyncEnvelope` 按记录归并；防回环（writerID + revision）
   - 触发：启动 / 前台 / 本地变更（debounce）/ 远端通知 / 计时心跳
3. **合并策略层**：为每类数据定义冲突规则（第 5 节）与会话所有权（第 6 节）。
4. **UI 层**：同步状态指示、接管按钮、冲突提示、最近同步时间。

数据流（写）：

```
本地 save() → SyncMeta.touch(key) → 标脏 → debounce 1.5s → 读远端 envelope
            → 与本地合并 → 写回容器（writerID=本机）→ 回写 App Group 镜像 → Widget reload
```

数据流（读/远端变化）：

```
NSMetadataQuery 回调 → 取远端文件 → 解析 envelope
  → 若 writerID==本机 且 revision 未变：跳过（防回环）
  → 否则与本地合并 → 落到 UserDefaults → 回写 App Group 镜像 → 发通知刷新 UI / Widget
```

---

## 4. 数据模型：扩展 WorkClocksData.json（schema v2）

现有 `WorkDocumentBackup` 是单一 `raw: [String: Data]`，无法按记录合并。升级为带元数据与合并键的结构：

```swift
struct SyncEnvelope: Codable {
    var schema: Int = 2                    // 格式版本，向后兼容 v1
    var revision: Int = 0                  // 单调递增，配合 writerID 防回环
    var writerID: String = ""              // 设备唯一 ID（如 UIDevice.identifierForVendor / 本机生成 UUID）
    var writerName: String = ""            // "Nick 的 iPhone" / "MacBook Pro"，UI 显示
    var writtenAt: Date = Date()

    var settings: WorkSettings?            // 设置
    var state: WorkState?                  // 本机实时状态（镜像，非权威，见第 6 节）
    var session: ActiveSession?            // 计时会话权威状态（新增）
    var days: [String: WorkDayRecord] = [:]      // key = "YYYY-MM-DD"
    var leaves: [WorkLeave] = []
    var autoStart: Date?
    var holidayImport: Data?               // 节假日可由网络刷新，优先级低
    var meta: [String: RecordMeta] = [:]   // 每条记录的更新时间/来源，用于合并
}

struct RecordMeta: Codable {
    var updatedAt: Date = Date()
    var deviceID: String = ""
}

struct ActiveSession: Codable {
    var id: UUID = UUID()
    var ownerID: String = ""               // 当前计时权威设备
    var phase: String = ""                 // "working" / "unpaid" / "paused"
    var startedAt: Date?                   // 本段起点
    var bankedSeconds: Double = 0          // 已结算累计（不含当前活跃段）
    var leaseUntil: Date = Date()          // 租约到期时间，靠心跳续租
    var updatedAt: Date = Date()
}
```

**元数据键约定（meta 的 key）**：
`settings`、`state`、`session`、`day:2026-12-09`、`leave:2026-12-09`、`autoStart`、`holiday`。

### 为什么不直接给 Core 结构体加字段

给 `WorkDayRecord` / `WorkLeave` / `WorkSettings` 直接加 `updatedAt` 会侵入所有读写路径，并波及 Widget、Intents、Kotlin 版对齐。采用**旁挂 meta 字典**的方式：数据模型不动，只需在现有 save 点集中调用 `SyncMeta.touch(key)`（改动点少且集中，见 8.2）。这是推荐做法；若后续需要更精细（如同一天的 seconds / unpaidSeconds 分别合并），再演进到记录内字段。

---

## 5. 冲突合并策略

核心原则：**按记录 key 合并，绝不整文件覆盖**；用一个字段级规则表兜底。

| 数据 | key | 冲突规则 | 理由 |
| --- | --- | --- | --- |
| 逐日账本 `days` | `YYYY-MM-DD` | 同一天取 `meta.updatedAt` 较新者；若时间差 < 2s 视为同一写入，取 `seconds`/`unpaidSeconds` 较大者 | 用户改的是不同日期，天然不冲突；同日并发极少，取新+兜底即可 |
| 请假 `leaves` | 按 `day` 唯一 | 同一天取 `updatedAt` 较新；删除操作也写 tombstone（见下） | 请假按天互斥 |
| 设置 `settings` | 单一 | 整体取 `updatedAt` 较新 | 薪资/班次/外观需保持一致，字段级合并收益低、风险高 |
| 自动记账起点 `autoStart` | 单一 | 取**较早**值 | 起点取早不取晚，避免漏补记 |
| 节假日导入 `holidayImport` | 单一 | 取 `updatedAt` 较新；且各自保留从网络刷新的能力 | 非关键数据，可重建 |
| 实时状态 `state` | 单一 | **不作为权威**，仅镜像；权威是 `session`（第 6 节） | 防止两台设备各自实时计时导致双算 |
| 会话 `session` | 单一 | 所有权/租约仲裁（第 6 节），不按时间戳简单比较 | 保证唯一计时权威 |

**删除的表示**：请假删除、某天工时清零等，必须用 tombstone（写入 `updatedAt` + 空值/0），否则合并时旧值会「复活」。现有 `WorkLeaves.remove` 与 `setSeconds(nil)` 需在保存时打 tombstone 标记。

**时钟偏差**：所有 `updatedAt` 来自设备本地时钟。要求两台设备开启「自动设置时间」；合并对 < 2s 的差做兜底；会话仲裁不依赖时钟先后，而依赖显式接管 + 租约（见下），从根本上规避时钟问题。

---

## 6. 接续计时（本次重点）

目标：A 正在计时 → B 能看到并在 B 上接着计 → A 自动转只读 → 账本只记一份工时。

### 6.1 核心概念：单一权威 + 租约

- 任意时刻**只有一个 `ownerID` 是计时权威**，只有权威设备把工时结算进账本。
- 权威设备计时期间每 **3 秒**写一次心跳：刷新 `session.leaseUntil = now + 9s`、`updatedAt`。
- 非权威设备是只读镜像：显示「A 的 iPhone 正在计时」，不能点开始/无偿。

### 6.2 状态机

```
空闲 ──本机点「开始」──> 本机持有会话(owner=本机, phase=working)
                              │
              心跳每 3s 续租（leaseUntil = now+9s）
                              │
        ┌─────────────────────┼──────────────────────┐
        │                     │                      │
  本机暂停/结束         他机点「接管」          租约超时(>9s 无心跳)
        │                     │                      │
   结算+释放会话        owner 改为他机，        会话进入「可接管」
   写账本(带 sessionID)  bankedSeconds 继承      任意设备可抢占
                              │
                       原 owner 下次心跳发现
                       owner != 自己 → 转只读
```

### 6.3 接管（handoff）时序

1. B 读到 `session.ownerID != B`，且 `leaseUntil` 未过期 → UI 显示「A 正在计时」+「接管」按钮。
2. B 点接管：
   - `bankedSeconds = 原 session.bankedSeconds + max(0, now - session.startedAt)`（把 A 已计段结算进基准）；
   - `ownerID = B`，`startedAt = now`（B 的新段起点），`phase` 保留，`leaseUntil = now + 9s`，`id` 可沿用或新建（沿用更利于账本去重）；
   - 写入容器，`revision += 1`。
3. A 下次心跳（≤3s）读到 `ownerID != A`：
   - 立即停止本地提交，清掉本地活跃段，进入只读镜像；
   - **不**把 A 本地累计再写账本（避免与 B 重复）。
4. B 成为权威后续租，继续计时；结束时由 B 把 `bankedSeconds + 当前段` 结算进当天账本，写 `day:YYYY-MM-DD`，并在记录 meta 里带 `sessionID` 去重。

### 6.4 防重复计时的两道闸

1. **所有权闸**：只有 `ownerID == 本机` 的进程允许结算写账本。
2. **sessionID 去重闸**：账本记录携带最近结算的 `sessionID`；同一 `sessionID` 的结算重复到达时忽略（幂等）。

### 6.5 边界情况

| 场景 | 处理 |
| --- | --- |
| A 离线（无网络）仍在计时 | A 本地继续显示计时；租约过期后 B 可接管。A 恢复联网发现被接管 → 放弃本地累计、转只读。A 离线期间的工时**不丢**：结算基准取 `startedAt`，由接管方按绝对时间补算 |
| 两台同时点「接管」 | 以先写入容器且 `revision` 更高者胜；另一方读到后转只读。UI 提示「已在另一台设备接管」 |
| 时钟偏差 | 时长按 `Date()` 绝对时间差计算；建议开启自动时间。接管瞬间的秒级误差可接受 |
| A 直接杀进程 / 锁屏 | 心跳停止 → 9s 后租约过期 → 可被接管；A 的未结算段由接管方按 `startedAt` 补算 |
| 跨天 | 由当前权威在跨天时把昨日 `session` 结算进昨日账本（写 `setSeconds(seconds, unpaidSeconds:)`），再开新一天会话 |
| 无偿打工与带薪切换 | `phase` 在 session 内流转（working ↔ unpaid ↔ paused），切换时把当前段结算进 `bankedSeconds` 并更新 `startedAt`，保证 seamlessly |

---

## 7. 同步引擎细节

### 7.1 容器与文件

```swift
let containerID = "iCloud.com.nickallendev.workclocks"   // 自定义共享容器，两端一致
let url = FileManager.default.url(forUbiquityContainerIdentifier: containerID)?
    .appendingPathComponent("Documents/WorkClocksData.json")
```

- 首次写入前若文件在云端未下载：用 `NSMetadataQuery`（`NSPredicate(format: "%K LIKE[c] '*WorkClocksData.json'", NSMetadataItemFSNameKey)`）触发 `startDownloadingUbiquitousItem`。
- 所有读/写包在 `NSFileCoordinator.coordinatingReadFile / coordinatingWriteFile` 内，避免本机 Widget 并发访问。

### 7.2 触发时机与节流

| 触发 | 动作 |
| --- | --- |
| App 启动 | 拉远端 → 合并 → 应用 → 启动监听 |
| 进入前台 | 拉一次远端合并 |
| 本地 save（设置/账本/请假/跨天） | `SyncMeta.touch` → debounce 1.5s → 合并写回 |
| 计时心跳（权威） | 每 3s 刷新 session 租约并写回 |
| `NSMetadataQuery` 远端变化 | 拉远端 → 合并 → 应用（防回环） |

### 7.3 防回环

`envelope.writerID` = 设备 ID，`revision` 递增。读到远端 `writerID == 本机 且 revision <= 本地基线` → 只更新基线、不应用、不回写。避免 A 写→B 读→B 写→A 读的乒乓。

### 7.4 与 Widget / 本地镜像

Widget 进程不直接读 iCloud 容器（权限与协调复杂）。主 App 合并完成后把结果回写 App Group 里的 `settings.json`/`state.json`/账本键，再 `WidgetCenter.reloadAllTimelines()`（iOS）/ `WidgetCenter` 等价刷新（macOS）。Widget 逻辑零改动。

### 7.5 账号边界：仅同一 Apple ID 同步（硬性要求）

**要求**：只有登录**同一个 Apple ID（iCloud 账号）** 的两台设备之间才同步；不同账号之间不得互相看到或写入对方的数据。

**平台保证（无需额外代码）**：iCloud 容器 `iCloud.com.nickallendev.workclocks` 下的数据天然归属于当前登录的 iCloud 账号。不同 Apple ID 访问同一个容器 ID 时，系统返回的是各自账号名下的独立空间，彼此不可见、不可写。因此「跨账号隔离」由 iCloud 平台强制保证，不需要在 App 内做账号校验或加密。

**必须处理的边界——账号切换 / 退出登录**：Apple 不公开「当前 iCloud 账号标识」明文，但提供 `FileManager.default.ubiquityIdentityToken`：它是一个不透明、可归档的 token，**随账号登录/退出/切换而变化**，退出登录时返回 `nil`。用它在本地做「账号指纹」即可防串号：

- 本地（非 iCloud，App Group 内）保存首次启用同步时归档后的 token（`lastIdentityToken`）。
- 当前 token 为 `nil`（未登录 iCloud / 关闭 iCloud Drive）：**关闭同步，纯本地运行**，UI 显示「未登录 iCloud，仅本地保存」，不发起任何云端读写。
- 当前 token == `lastIdentityToken`：正常双向同步。
- 当前 token 改变（用户换了 Apple ID）：**立即暂停自动同步**，弹窗让用户二选一，避免把 A 账号数据写进 B 账号容器：
  1. **以云端为准**：放弃本地数据，拉取当前账号容器数据覆盖本地，更新 `lastIdentityToken`；
  2. **以本地为准**：把本地数据作为当前账号的初始数据上传（覆盖该账号容器），更新 `lastIdentityToken`。
- 首次启用（本地无 token）：记录当前 token 后启用同步，按第 5 节规则与云端合并，**不静默覆盖本地**。

**家庭共享 ≠ 同一账号**：家庭共享成员各自用自己的 Apple ID，容器数据不共享。UI 文案需注明「需在两台设备登录同一 Apple ID，家庭共享不包含在内」。

> 说明：token 只在本机与自己的历史值比较，用于检测「本机账号是否变化」；不同设备间的数据一致性仍由 iCloud 容器按其归属账号保证。两端能互相同步的前提是**都声明同一个容器 ID 且登录同一 Apple ID**。

---

## 8. 实施步骤（分阶段验收）

### 阶段 0 — 账号与配置（用户操作，阻塞后续）
1. Apple Developer 后台：为 `com.nickallendev.workclocks.ios` 与 `com.nickallendev.workclocks` 两个 App ID 开启 iCloud（含 iCloud Documents）。
2. 创建自定义容器 `iCloud.com.nickallendev.workclocks`，并勾选到两个 App ID。
3. 确认本地 dev 签名所用 provisioning profile 包含该容器（当前是「自动签名编译 + 手动 codesign 注入 entitlements」，entitlements 文件必须含容器 key，否则 API 返回 nil）。

**最小验证 demo**：两端各写 `iCloud://Documents/probe.txt`，真机 A 写、真机 B 能读到 → 容器通了再往下做。

### 阶段 1 — 同步层骨架
新增 `WorkCloudSync.swift`（两端共用同一份，仅容器 ID 常量一致）；实现 envelope v2 编解码、`SyncMeta`、容器定位、下载触发、`NSFileCoordinator` 读写、防回环、debounce，以及 `ubiquityIdentityToken` 账号指纹检测与账号切换闸门（7.5）。

### 阶段 2 — 合并策略
实现第 5 节规则表；在 `WorkStore` / `WorkDayStore` / `WorkLeaves` 的 save 点集中插入 `SyncMeta.touch(key)` 与 tombstone。此步完成后，设置/账本/请假可双向同步。

### 阶段 3 — 接续计时
实现 `ActiveSession` 状态机、心跳、接管 UI、两道防重闸、跨天结算。

### 阶段 4 — UI 与可观测性
设置页增加「iCloud 同步」分组：开关、状态（已同步/同步中/另一台计时中/未登录 iCloud）、最近同步时间、writerName、手动「立即同步」、冲突提示与处理入口，以及账号切换时的「以云端为准 / 以本地为准」二选一弹窗（7.5）。

### 阶段 5 — 验证与打包归档
按第 9 节清单双真机验证；通过后打包：建议 iOS 1.8.0 / macOS 1.9.0（feature 版本，编号待定），归档到 `WorkClocks/iOS/`、`WorkClocks/macOS/`，更新 `归档说明.md`。

---

## 9. 验证方案（双真机，同一 Apple ID）

| # | 场景 | 预期 |
| --- | --- | --- |
| 1 | A 改薪资/班次 → B 前台 | B 设置同步，工时计算一致 |
| 2 | A 改某天工时、产生无偿黄框 → B | B 日历黄框与数字同步 |
| 3 | A 请假 → B | B 看到请假与额度一致 |
| 4 | A 开始计时 → B | B 显示「A 正在计时」，不可点开始 |
| 5 | B 点接管 → A | A ≤3s 转只读；B 继续；当天账本只记一份、时长≈A段+B段 |
| 6 | 并发改同一天 | 不丢数据，取较新；差异大时有冲突提示 |
| 7 | A 离线改 → 联网 | 合并后 B 看到变更，无重复 |
| 8 | 卸载重装 | 从 iCloud 拉回全部数据 |
| 9 | Widget 显示 | 同步后小组件数据最新 |
| 10 | 跨天 | 昨日工时落盘一份，两端一致 |
| 11 | 两台设备登录**不同** Apple ID | 互相看不到对方数据，不串号 |
| 12 | 本机退出 iCloud 再登录 | 退出后仅本地保存、不读写云端；登录触发账号指纹比对，按 7.5 处理 |
| 13 | 本机换成另一个 Apple ID | 暂停同步并弹「以云端为准 / 以本地为准」，选择前不写云端 |

---

## 10. 风险、边界与取舍

- **最终一致，非实时**：iCloud 同步延迟秒级到分钟级，UI 需明确「同步中/已同步」，不要承诺瞬时一致。
- **必须真机**：模拟器不支持 iCloud；验证至少两台真机（或 iPhone + Mac）同 Apple ID。
- **签名是硬门槛**：entitlements / profile 配错时 `url(forUbiquityContainerIdentifier:)` 返回 nil，功能静默失效。阶段 0 的 probe demo 必须先过。
- **冲突无法 100% 自动完美**：同日并发 + 时钟偏差是固有难题；提供冲突提示与「以 A 为准 / 以 B 为准」手动兜底。
- **接管有秒级误差**：绝对时间计算 + 心跳周期 3s，接管点存在 ≤3s 误差，可接受。
- **隐私与成本**：数据存用户自己的 iCloud 容器，不经第三方；数据量极小，个人 5GB 配额可忽略。
- **账号边界由平台保证**：跨 Apple ID 天然隔离，无需额外加密；但账号切换必须用 `ubiquityIdentityToken` 检测并暂停自动同步，否则会串号（见 7.5）。
- **不覆盖 Android**：Android 无 iCloud，需另案（Google Drive / 本地导出导入），本方案不改动 Android 代码。
- **向后兼容**：schema v1 备份文件需能读入并升级到 v2；旧版本 App 读到 v2 文件时应忽略未知字段（Codable 默认容错）而不崩溃。

---

## 11. 待你确认的开放问题

1. 共享容器 ID 是否就用 `iCloud.com.nickallendev.workclocks`？（若你已有其它容器名请指定）
2. 接管触发方式：B 上放一个显式「接管」按钮（推荐，防误操作），还是检测到租约过期自动接管？
3. 冲突提示的粒度：仅提示「有冲突，已取较新」，还是提供逐条 A/B 选择 UI？（后者开发量明显更大）
4. 是否需要在阶段 0 由我产出一份「Apple Developer 后台配置清单 + entitlements 文件模板」，方便你照着配？
5. 账号切换策略是否采用 7.5 的方案：检测到换了 Apple ID 即暂停同步并弹「以云端为准 / 以本地为准」二选一？（若想更省事可改为静默以本地为准覆盖该账号云端）

确认后我即可按阶段 1 开始落地代码。
