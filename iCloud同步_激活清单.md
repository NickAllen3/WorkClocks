# WorkClocks iCloud 自动同步 —— 激活清单（iOS 1.8.0 / macOS 1.9.0）

> 同步引擎代码已完整落地并编译通过，但**默认关闭**。原因：iCloud 能力必须在 Apple Developer 后台配置，配错会导致签名失败或同步静默失效；且本环境无法做双真机验证。按下面步骤操作即可激活。

## ⚠️ 2026-12-10 实测更新：当前签名账号是免费 Personal Team，无法启用 iCloud

在 iOS 1.8.5 / macOS 1.9.5 上尝试打开容器方案时，真机构建直接报错：

```
Provisioning profile "...com.nickallendev.workclocks.ios" doesn't include the iCloud capability
No Accounts: Add a new account in Accounts settings.
```

排查结论（决定性）：Xcode 中 Team `YOUR_TEAM_ID` 的实际类型是 **`isFreeProvisioningTeam = 1` / `Personal Team`（免费个人团队）**。苹果规定 **iCloud capability 只对付费 Apple Developer Program 会员开放**，免费 Personal Team 的描述文件永远不会包含 ubiquity-container entitlements。因此——

- **路径 A（推荐，零成本）**：不用容器方案。继续用已默认开启的「文档文件夹」自动双向同步（绑定 iCloud Drive 文件夹即可），并把设置页里那个显示「未启用（本地模式）」的容器区块改正文案或移除，避免误导。
- **路径 B（需付费）**：加入 Apple Developer Program（$99/年），用付费 Team 重新签发两个 App ID、开启 iCloud 并创建共享容器 `iCloud.com.nickallendev.workclocks`，再按下面第 1~5 步激活。代码已就绪，届时只需重新签名打包。

> 换句话说：下面第 1 步「App ID 勾选 iCloud」这个动作，在免费 Personal Team 下在后台**根本不会出现 iCloud 选项**——这不是操作顺序问题，是账号权限问题。

---

## 0. 前置条件

- Apple Developer 账号（Team ID：`YOUR_TEAM_ID`），且是这两个 App ID 的持有者：
  - iOS：`com.nickallendev.workclocks.ios`
  - macOS：`com.nickallendev.workclocks`
- 两台设备登录**同一个 Apple ID**，且该账号已开启 iCloud Drive。
- 明确：只有同一 Apple ID 下才同步；不同 Apple ID 互相隔离（由 iCloud 容器从平台层面保证）。
- 计时状态不同步，各设备独立；本次接续计时代码就绪但默认关闭，需单独开启并验证。

---

## 1. Apple Developer 后台配置（一次性）

1. 登录 [Apple Developer](https://developer.apple.com/account) → Certificates, Identifiers & Profiles → Identifiers。
2. 分别选中 iOS 与 macOS 两个 App ID，在 Capabilities 里勾选 **iCloud**，点 Configure。
3. 创建一个共享 iCloud 容器：`iCloud.com.nickallendev.workclocks`，并勾选到上面两个 App ID（两端必须用**同一个**容器）。
4. 保存后，重新生成 / 刷新两个 App ID 的 provisioning profile（Xcode 自动签名则会自动同步 entitlements）。
5. 关键校验：签名产物里的 entitlements 必须包含 `com.apple.developer.ubiquity-container-identifiers = iCloud.com.nickallendev.workclocks`。可用命令检查：
   ```
   # iOS IPA 解包后
   codesign -d --entitlements - Payload/WorkClocks.app
   # macOS
   codesign -d --entitlements - /Applications/WorkClocks.app
   ```
   若看不到 ubiquity key，说明后台 / profile 没配好，`url(forUbiquityContainerIdentifier:)` 会返回 nil，同步静默失效。

---

## 2. 代码开关（两端各一处）

文件：`Shared/WorkCloudSync.swift`（两端各有一份，内容相同）

```swift
static let enabled = false        // 改为 true 激活数据同步
static let handoffEnabled = false // 需要「A 计时、B 接管」时再改为 true
```

- 只改 `enabled`：启用设置 / 账本 / 请假 / 节假日的双向同步，计时各设备独立（推荐先这样验证）。
- `handoffEnabled` 也改 `true`：启用接续计时（心跳 + 接管）。**建议等数据同步在双设备验证稳定后再开**，因为涉及工时准确性。

---

## 3. 切换 entitlements

**iOS**（源码目录 `ios-auto-resign/sources/workclocks`）：
- 工程里 `CODE_SIGN_ENTITLEMENTS = Config/WorkClocks.entitlements`（不含 iCloud）。
- 激活时把签名的 entitlements 换成 `Config/WorkClocks.iCloud.entitlements`：
  - 方式 A：在 Xcode Target → Signing & Capabilities 里勾选 iCloud 并添加容器（会改 pbxproj）；
  - 方式 B：把 `Config/WorkClocks.iCloud.entitlements` 复制覆盖 `Config/WorkClocks.entitlements`（注意保留 App Group 那一项，模板里已包含）。
- Widget 不需要 iCloud（只读本地镜像），保持 `WorkClocksWidget.entitlements` 不变。

**macOS**（源码目录 `ios-auto-resign/sources/workclocks-macos`）：
- `build.sh` 第 3 步手动 codesign 用的是 `Config/WorkClock.entitlements`。
- 激活时把该行改成 `--entitlements Config/WorkClock.iCloud.entitlements`（模板已含 App Group + 容器）。
- Widget 的 entitlements 保持不变。

> 提醒：切换 entitlements 后必须重新走完整签名流程，并用第 1 步第 5 条命令确认 ubiquity key 已注入。

---

## 4. 重新编译打包

```bash
# iOS 真机
cd ios-auto-resign/sources/workclocks
xcodebuild -project WorkClocks.xcodeproj -scheme WorkClocks -configuration Release \
  -destination 'generic/platform=iOS' -derivedDataPath build-device \
  DEVELOPMENT_TEAM=YOUR_TEAM_ID CODE_SIGN_STYLE=Automatic build

# macOS（含签名 + 安装）
cd ios-auto-resign/sources/workclocks-macos
./build.sh
```

---

## 5. 最小连通性验证（强烈建议先做）

在没接入业务逻辑前，先确认容器真的通了：
1. 两台设备都装好激活版、登录同一 Apple ID。
2. 设备 A：改一下薪资或某天工时 → 等 2~3 秒（或设置页点「立即同步」）。
3. 设备 B：打开 App 进入设置 → 状态应显示「已开启 · 同一 Apple ID 自动同步」；薪资 / 账本变化应出现。
4. 设置页「iCloud 自动同步」区块的「上次同步」时间应更新。

若 B 一直显示「未登录 iCloud」或数据不变：
- 用第 1 步第 5 条命令确认 ubiquity key；
- 确认两台是同一 Apple ID 且 iCloud Drive 已开；
- 确认容器 ID 两端完全一致、且都勾选到各自 App ID。

---

## 6. 完整验证清单（激活后）

| # | 场景 | 预期 |
| --- | --- | --- |
| 1 | A 改薪资 / 班次 → B | B 同步，工时计算一致 |
| 2 | A 改某天工时、产生无偿黄框 → B | B 日历黄框与数据同步 |
| 3 | A 请假 → B | B 请假记录与额度一致 |
| 4 | A 删请假 → B | B 同步删除，旧值不复活 |
| 5 | 两台登录不同 Apple ID | 互相看不到数据 |
| 6 | 换 Apple ID / 退出重登 | 暂停同步并弹二选一，选择前不写云端 |
| 7 | 卸载重装 | 从 iCloud 容器恢复数据 |
| 8 | （handoff 开启后）A 计时 → B 接管 | A 转只读，账本只记一份工时 |

---

## 7. 已知边界

- 模拟器不支持 iCloud，必须用真机验证。
- 首次同步前，若两端本地都有数据，会按「按记录取较新」合并，不会整文件覆盖；但同一天两端都改过且时间接近时仍可能产生意外结果，建议激活前先以一端为准。
- 接续计时开启后由 3s 心跳 + 9s 租约仲裁，接管点存在 ≤3s 误差；离线期间按绝对时间补算。
- 数据存用户自己的 iCloud 容器，不经第三方；数据量极小。

---

## 8. 相关文件索引

| 文件 | 作用 |
| --- | --- |
| `iCloud同步方案.md` | 完整技术方案（架构、合并规则、接续计时状态机） |
| `iOS/1.8.0/`、`macOS/1.9.0/` | 本版产物与说明 |
| 源码 `Shared/WorkCloudSync.swift` | 同步引擎（含 enabled / handoffEnabled 开关） |
| 源码 `Config/*.iCloud.entitlements` | 带 iCloud 容器的签名模板 |
