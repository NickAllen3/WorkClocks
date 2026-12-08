# WorkClocks Android 版（Android 17 / 小米 17 Pro / 澎湃 OS 4）

本工程由 iOS 1.7.1 源码与 `index.html` 说明书移植而来。**本轮交付范围：桌面小组件（含其依赖的 App 配置界面）；锁屏部分按需求暂不实现。**

小组件严格按小米开发者平台《小部件技术规范与系统能力说明》实现，功能与配色取自 `index.html`。

## 一、工程信息

| 项目 | 值 |
| --- | --- |
| 包名 | `com.nickallendev.workclocks` |
| minSdk / targetSdk / compileSdk | 26 / 37 / 37（Android 17） |
| 工具链 | JDK 17 + Gradle 9.3.1 + AGP 9.1.1 + Kotlin 2.2.20（Compose 编译器插件） |
| UI | Jetpack Compose + Material 3 |
| 桌面小组件 | 原生 AppWidget + RemoteViews：4x2「工时详情」 |
| 存储 | SharedPreferences + JSON 镜像 + SAF 文档树 |

## 二、已产出 APK

**当前版本：`release/WorkClocks-Android-1.7.1-debug.apk`**（调试签名，18 MB，SHA-256 `cc65c91d73bf1c11ecce82122920bc7439cdaceac102706786fb4bdf9573a788`）。

- **1.7.1 对齐 iOS 1.7.1**：新增 `WorkDayStore` 逐日工时账本（`workDays.v1`），升级时一次性清除旧 `workMonthly.v1`；「本月工时」改为逐日汇总 + 今日实时值，跨天按日覆盖。首页统计卡内嵌工作日历，已过且记录工时的日期填充浅豆绿 `#A8D5BA`；点击日期弹出当日设置，可设置当天工作/请假与往日工时，今日只读。文档备份同步纳入逐日账本。桌面小组件以用户提供的 `WorkClocks-Android-1.2.0-debug.apk` 为基准重新制作：Provider 注册、300×110dp 尺寸、刷新机制、配色、按钮交互与签名证书全部沿用基准，并按 MIUI 桌面截图还原「原有小组件」外观——右侧灰框自上而下堆叠、两个横贯宽度的圆角按钮、标签改为「本月工时」；左侧区域与全部 17 个绑定 id 保持不变。逐项核对与回退方式见《桌面小组件说明.md》及 `docs/widget-baseline/`。
- 已在本地真实编译通过：`./gradlew assembleDebug` → `BUILD SUCCESSFUL`。
- 已用 `aapt2` 校验 APK 清单：compileSdk/targetSdk 为 37；两个小组件 receiver 均为 `android:exported=true`，且不再声明独立进程。
- **1.0.1 修复**：主界面增加状态栏/导航栏安全区内边距并按主题切换状态栏图标明暗，解决顶部图标与「工作中」胶囊、设置按钮重叠。
- **1.0.2 变更**：设置页「上班时段 / 午休」按参考图合并为单卡片——时间改为带上下箭头的步进选择器（点击时间可打开系统时间选择器），「午休」开关更名为「扣除午休」，午休开始/结束合并为「午休时段」一行。
- **1.0.2b 修复**：步进箭头改用 Canvas 绘制三角形并垂直居中，消除字符字形偏下。
- **1.0.3 关键变更（小组件可见性）**：HyperOS「小部件中心」只展示已通过小米审核上架的 `miuiWidget`；未上架应用若声明 `miuiWidget=true`，会被移出「安卓小部件」原生池，导致两个入口都找不到。因此移除 `miuiWidget` 等小米标识，改走标准 Android AppWidget 通路——安装后即可在「小部件中心 → 安卓小部件」找到「工时详情」。尺寸、独立进程、根布局、圆角、静态深色模式等小米物理规范保留；刷新改为 App 启动时注册 AlarmManager 每分钟重绘 + App 内变更主动刷新。
- **1.0.4 修复（小组件载入报错）**：用户真机反馈添加小组件时提示「载入窗口小部件时出现问题」。本版做了两处处理：① 移除 4 个 Receiver 的 `android:process=":widgetProvider"` 独立进程声明——独立进程是 HyperOS 上标准 AppWidget 绑定失败的常见诱因，且当前已不走小米小部件通路，无需保留；② 给 `onUpdate` 加可诊断兜底视图 `widget_fallback.xml`：若构建 RemoteViews 再次失败，桌面会直接显示异常类型与出错行号（如 `IllegalStateException: xxx @WidgetViews.kt:38`），而不是笼统的载入错误，便于精确定位。
- **1.0.4 变更（设置页）**：按真机反馈去掉时间框后面的上下箭头，时间改为框内居中显示，点击时间仍可打开系统时间选择器。
- **1.0.5 修复（设置页标签竖排）**：1.0.4 的时间框误用 `fillMaxWidth()`，把同行标签 `weight(1f)` 挤成单字竖排；改为固定宽度（上班/下班 104dp、午休 88dp），字号 16sp，时间居中。
- **1.0.5 关键修复（小组件载入失败）**：桌面显示的是系统默认错误视图（非红字兜底），证明异常发生在桌面进程 inflate RemoteViews 阶段。逐项排查并修正：① PendingIntent 由 `FLAG_MUTABLE` 改为标准 `FLAG_IMMUTABLE`（可变 PendingIntent 会被 HyperOS 桌面拒绝渲染）；② 根布局 id 由 `@android:id/background` 改为普通 `@+id/widget_root`（与宿主 id 冲突）；③ 移除所有自定义 shape/layer-list/clip/gradient 背景，改纯色 `@color`；④ 移除中布局 `?android:attr/progressBarStyleHorizontal`，改显式 `@android:style/Widget.ProgressBar.Horizontal`。另加通知栏诊断：若仍有异常，会发「WorkClocks 小组件异常」通知显示具体错误。
- **1.0.6 关键修复（对照正常版 APK）**：反编译 `WorkClocks-1.4.0-HyperOS4-mod(4).apk` 后发现三处与正常版不一致的高风险点：① `appwidget-provider` 的 `minWidth/minHeight` 由 `@dimen` 引用改为字面 dp，并补齐 `minResizeWidth/Height`、`maxResizeWidth/Height`、`previewImage`、`previewLayout`；② Provider/Tick/Action 由 `.widget` 子包迁回应用根包；③ 布局改回 `FrameLayout` 根 + 固定色值 + 静态 shape/layer-list drawable，并在 `onEnabled`/`onAppWidgetOptionsChanged` 主动重绘。进度条恢复 `max=1000` + `widget_progress.xml`。PendingIntent 仍为 `FLAG_IMMUTABLE`，不声明 `miuiWidget`，无独立进程。
- **1.0.7 刷新与布局**：15 秒精确闹钟 + 每次 Tick 重新排程；倒计时改用 `Chronometer` 每秒自走（`h:mm`）。4×2 布局按真机图调整为「今日已挣 + 进度」与「倒计时 + 本月工时/无偿 + 纵向请假/无偿打工」；尺寸改 300×150dp、外框圆角 20dp、内卡片 10dp，对齐澎湃 OS 4 原生日历组件。
- **1.0.8 闪退/组件报错修复**：声明 `SCHEDULE_EXACT_ALARM`，`scheduleTick` 增加 `canScheduleExactAlarms()` 判断与 try/catch 降级（无权限时改 15 秒非精确闹钟）；修正 Chronometer 格式为 `%s`。
- **1.0.9 按钮优化 + 闪退诊断**：按标注图加深「请假/无偿打工」底色，图标缩小并紧贴文字、整体居中；新增全局崩溃日志，下次启动弹出可复制的「上次闪退日志」对话框。
- **1.1.0 按钮裁切与卡片对比度**：压缩 4×2 右列纵向尺寸（按钮 32→25dp、倒计时框 30→24dp、padding 10→6dp），两个按钮完整可见；右侧卡片底色由近透明改为不透明 `#EAF0EA`，与浅色外框形成深浅区分。
- **1.1.1 小组件刷新根因修复**：真机 16:51 截图显示「距离下班 4:07:28」且跨下班点后进度条不变，根因有两点：① HyperOS 桌面进程对 RemoteViews 中 Chronometer 的 `setBase`/`setCountDown` 支持不稳定，倒计时从开机时间正计时或显示负值；② 单条精确闹钟在权限变化/系统清理后无兜底，导致快照长期不更新。本版将倒计时改为由快照直接计算的普通 TextView（每次重绘写入准确剩余时间），并改为「精确闹钟 + 允许休眠的非精确闹钟」双通道、每次 Tick 重新排程；新增开机/升级/时间时区变化接收器，设置页提供权限状态与手动刷新入口。
- **1.1.2 iOS 版小组件 1:1 重绘**：对照 iOS `HomeWidgetView.medium` 与用户截图，统一视觉参数：货币符号独立小字号、金额数字 28sp/22sp 基线对齐；状态点 5dp、状态文字深色 semibold；进度条轨道改为浅灰、填充仍为金→薄荷渐变；右卡片改为无描边的浅灰绿 `#E8ECE8`、12dp 圆角；两个按钮统一为 iOS `subtle` 胶囊（同底色、无描边，仅文字/图标分别用天蓝/危险红）；「无偿打工」图标改为礼物图标；倒计时改等宽字体；预览图同步更新。
- **1.1.3 4×2 留白压缩与对齐修正**：按真机标注图放大状态文字（10→12sp）、「今日已挣」（9→11sp）、金额（28→34sp）、底部日薪/百分比（8→10sp）、里程碑标题（9→11sp）、倒计时（17→22sp）、统计值（9→12sp）、按钮文字（10→11sp）与图标（12→13dp），按钮高度 25→30dp；「距离上班」标题由居中改为与倒计时左对齐；倒计时区域改为弹性占满剩余高度，移除统计与按钮之间的弹性空白，整体填充更饱满。预览图同步。
- **1.1.4 2×2 留白检查与填充优化**：按 4×2 同一标准复核「工时速览」：外边距 14→10dp，状态文字 10→11sp、班次时间 8→9sp、「今日已挣」9→10sp、金额 22→26sp（货币符号 10→12sp）；里程碑卡片改为标题与倒计时上下排列、均左对齐（与 4×2 一致），倒计时 16→18sp 并改用等宽字体，卡片改为弹性占满剩余高度，移除卡片与按钮间的弹性空白；按钮文字 9→10sp、图标 11→12dp，保持 30dp 高度。预览图同步重绘。
- **1.2.0 高度对齐、单组件与柔光玻璃**：按系统日历 4×2 的标准尺寸将组件高度由 150dp 降为 110dp，并锁定 300×110dp 不可拉伸；右侧信息卡由纵向堆叠改为「里程碑/统计 + 双按钮」横向排布，在压缩高度后保留全部信息；移除 2×2「工时速览」组件及其 Provider/资源/引导文案；组件顶部状态行右侧增加 `WorkClocks` 名称；外框与信息卡改用半透明渐变、双层描边与左上柔光的 PNG 资源，近似 HyperOS 4「柔光玻璃」材质，并保留浅色/深色两套。预览图同步重绘。
- 安装：`adb install -r release/WorkClocks-Android-1.7.1-debug.apk`。

工程内 `.toolchain/` 为本次下载的 JDK / SDK / Gradle 工具链缓存（约 700 MB），不参与版本管理；如不需要可删除。删除后如需重新构建，用 Android Studio 打开工程并安装 SDK Platform 37、Build Tools 37 即可。

## 三、桌面小组件使用

桌面双指捏合 → 添加小组件 → WorkClocks → 选择「工时详情」(4×2)。
组件与基准 APK 的逐项核对、外观还原说明与回退方式见《桌面小组件说明.md》；选择器预览图见交付目录 `小组件预览.png`。

- 点击组件内容区打开 App；点击「请假」打开 App 并自动弹层；点击「无偿打工」直接切换状态。
- 刷新方式：App 启动时注册 AlarmManager 15 秒重绘（精确 + 非精确双通道）+ App 内数据变更主动刷新 + 开机/时间变化重排 + 系统 `updatePeriodMillis=1800000` 兜底。曝光刷新依赖 `miuiWidget` 标识，标准通路下不可用。
- 若组件加载到错误兜底视图（红字显示错误类型与行号），请把该文字截图反馈，以便定位剩余问题。

## 四、规范遵循清单（标准通路优先）

1.0.3 起改走标准 Android AppWidget 通路，以下小米物理规范仍保留；依赖 `miuiWidget` 标识的能力（曝光刷新、版本号、原生池展示）在未上架阶段不可用。

| 条款 | 1.0.4 实现 |
| --- | --- |
| 独立进程 | 1.0.4 起移除：标准 Android AppWidget 通路无需独立进程，且独立进程在 HyperOS 上易导致组件绑定超时；上架小米小部件中心后再按手册恢复 |
| 尺寸 | 仅 4×2 = 300×110dp（与系统日历一致），`resizeMode=none` |
| 数据恢复 | 实现 `onRestored` 与 `miuiIdChanged` 迁移，按新 id 重绘 |
| 页面跳转 | `PendingIntent.getActivity`，并用 `FLAG_MUTABLE` 以便解析宿主参数 |
| 根布局 | `@android:id/background`、`match_parent`、非透明背景 |
| 布局兼容 | 根布局居中 + 内容区权重布局，适配 4×6/5×6 网格、搜索框/虚拟键变化与 1K/2K 屏 |
| 深色模式 | 仅用 `values`/`values-night` 静态资源，不在 RemoteViews 中动态设色 |
| 可见性 | `android:exported=true` 且**不声明** `miuiWidget`（未上架时声明会导致组件从原生池移除） |
| 刷新 | App 启动时注册 AlarmManager 15 秒双通道重绘 + App 内变更/开机/时间变化主动刷新 + `updatePeriodMillis=1800000` 兜底 |
| 上架后恢复 | 审核通过后可在两个 receiver 恢复 `miuiWidget=true`、`miuiWidgetRefresh=exposure`、`miuiWidgetRefreshMinInterval=10000` 及 `miuiWidgetVersion=1`，并递增版本号 |

## 五、目录结构

```
app/src/main/java/com/nickallendev/workclocks/
├── MainActivity.kt               App 入口
├── WorkModel.kt                  界面状态与动作封装
├── core/WorkClockCore.kt         设置/节假日/计薪/状态机/快照/存储/格式
├── core/DocumentVault.kt         SAF 文档树备份
├── widget/WidgetProviders.kt     Provider（独立进程、迁移、恢复）
├── widget/WidgetViews.kt         RemoteViews（纯静态资源配色）
├── widget/WidgetRefresh.kt       刷新与 PendingIntent
└── ui/                           主界面、设置、请假、月历、桌面组件添加引导
app/src/main/res/layout/           widget_medium.xml / widget_medium_preview.xml / widget_fallback.xml
app/src/main/res/xml/              widget_medium_info.xml
app/src/main/res/drawable/         widget_background.png、bg_wbox_light.png、bg_wpill_*.xml 等
docs/widget-baseline/              1.2.0 基准 APK 反编译规格与可回退的原始布局
app/src/main/res/values(-night)/   配色与尺寸
release/                           已构建 APK
```

## 六、已知限制

详见 `适配说明.md`。核心结论：WidgetKit 时间线无等价机制（改用 AlarmManager 每分钟重绘）；iCloud Drive 改为 SAF 文档树且卸载后需重新绑定；SF Symbols 用色点与文案替代。锁屏展示本轮不实现。若小组件仍加载失败，错误兜底视图会显示具体异常类型与行号。
