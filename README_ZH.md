[English](README.md) | **简体中文**

# BoardForge Kit for Flutter

> ### 🎮 [在线交互试玩 →](https://stephencolor.github.io/flutter-ai-starter-kit/#kanban)
>
> 下面这块看板的可点击 HTML 复刻：拖动卡片、撑爆 WIP 上限、批量移动再一步撤销。不用安装、不用注册；语音套件与对话套件在同一页面，十款套件一页看完。

**一套能撑过真实冲刺的看板引擎：分数排序键、原子移动与类型化拒绝、WIP 上限、批量撤销、可保存的筛选视图——零第三方依赖。**

<p align="center">
  <img src="showcase/screens-overview.png" alt="平板与手机上的看板、满列拒绝投放、搜索高亮、卡片详情与深色模式" width="880">
</p>

本仓库是公开展示页。源码是商业包，在
[Gumroad（$1.90）](https://stephencolor.gumroad.com/l/flutter-boardforge-kit?utm_source=github&utm_medium=repo&utm_campaign=flutter-boardforge-kit) 与
[Codester](https://www.codester.com/items/78291/boardforge-kit-flutter-kanban-board-engine)
出售。这里没有任何 `.dart` 文件。

---

## 为什么值得买：三个反复重写的问题

**1. 拖一张卡，整列都要重写。** 用 `int order` 存顺序，把第 2 张拖到第 1 张上面，就要重排下面所有卡：几百行写入、列表肉眼可见地跳动，两台设备同时拖还会丢更新。BoardForge 用**分数排序键**：卡片落在两个邻居之间时，只为它算一个新字符串，其余卡片一个都不动。

**2. WIP 上限只是装饰。** 标题写着"进行中 · 最多 3"的列，如果还能塞进第 4 张，那它只是文案而不是规则。所有移动都经过同一个引擎：统计目标列占用、加上进入的卡片，超出就返回 `wipLimit` 类型的拒绝，而不是照样写库。拖动悬停时列边框会变红，手指抬起前就知道会被拒绝。

**3. 撤销只回退五张里的一张。** 看板上批量操作才是常态——选中三张、移到 Review——用逆操作做撤销，只会恢复一张，看板停在半路。BoardForge 保存**不可变的看板快照**，所以批量移动是一步、一个标签、一次撤销。

<p align="center">
  <img src="showcase/screen-2-board.png" width="620" alt="四列，带 WIP 徽标：4/5、3/3、2/2">
  <br>
  <img src="showcase/screen-5-drag.png" width="400" alt="两张卡片之间的投放插入线">
  <img src="showcase/screen-7-wip.png" width="400" alt="满列在拖动悬停时变红">
</p>

## 包含什么

| 模块 | 内容 |
| --- | --- |
| **排序键** | `RankKey`：base62 分数索引，`between` / `after` / `before` / `sequence`；键永远不以 `0` 结尾，比较就是普通字符串比较，追加一千次仍然只有十几个字符 |
| **看板模型** | `Board`、`BoardLane`、`BoardCard`：不可变、按 rank 排序，`validate()` 可检查导入数据；标签、清单、负责人、优先级、截止日期、阻塞原因 |
| **移动引擎** | `BoardMover`：单张与批量移动、同列索引修正、WIP 上限、`moveToEnd`、`rebalance`、`wouldExceedWip`，以及类型化拒绝（`noSuchCard`、`noSuchLane`、`wipLimit`、`unchanged`、`emptySelection`） |
| **撤销** | `BoardHistory`：有上限的快照栈、带标签、支持重做，新操作会清空重做分支 |
| **多选** | `BoardSelection`：点选、按可见顺序的范围选择、全选、删除后 `retain` 清理、按看板顺序取出批量 |
| **筛选视图** | `BoardQuery`：多词搜索与高亮区间、标签 AND/OR、优先级、截止日期分组、负责人、只看阻塞，三种排序 |
| **日期** | `DueBucket` 与 `civil_day`：逾期 / 今天 / 明天 / 本周 / 下周 / 更晚，按"日历日编号"计算，夏令时那一夜不会把"今天"算错 |
| **控制器** | `BoardController`：一个 `ChangeNotifier` 管视图、选择、拖拽会话、撤销、增删改和可注入的时钟 |
| **组件** | `BoardView`（拖拽到边缘自动滚动）、`BoardLaneColumn`（WIP 徽标 + 每个间隙都是投放区）、`BoardCardTile`、`BoardToolbar`、`CardDetailSheet`、空状态 |
| **主题** | `BoardThemeData` 主题扩展：一个种子色出浅色与深色、8 个标签色、5 个列色，没有配置时回落到环境 `ColorScheme` |
| **演示** | *Lumen Notes*：五列、15 张卡的冲刺看板，含满列、逾期卡、阻塞卡与批量移动 |
| **质量** | `flutter analyze` 零问题、**292 项测试**、320/360/430dp × 1.0/2.0/3.0 倍字号、浅色与深色、RTL，发货 ZIP 解压后干净目录复测 |

<p align="center">
  <img src="showcase/screen-1-phone.png" width="230" alt="手机上的看板">
  <img src="showcase/screen-3-search.png" width="230" alt="带高亮的搜索">
  <img src="showcase/screen-6-sheet.png" width="230" alt="卡片详情面板">
  <img src="showcase/screen-9-dark.png" width="230" alt="深色模式">
</p>

## 一次移动是怎么发生的

```dart
final MoveResult result = controller.moveCard(
  cardId: 'c-toolbar',
  toLaneId: 'review',
  index: 0,                  // 目标列当前显示中的槽位
);
if (!result.ok) {
  showSnack(result.detail!); // "Review is limited to 2 cards"
}
```

- `index` 从 `0` 到 `laneLength`（等于追加）；同列移动时引擎会减掉位于落点上方的卡片。
- 只有被移动的卡片会拿到新键：一次拖拽是 O(1) 次写入，而不是 O(列长)。
- 被拒绝的移动返回类型化的 `failure` 与现成 `detail`，并且不写撤销记录。
- 撤销保存上一份看板，所以批量移动是一步，改名也不会按每次按键污染历史。

## 排序键

```dart
RankKey.first();                  // '0V'
RankKey.between('0V', '0W');      // '0VV'  插到前两张之间
RankKey.after('0V');              // '0W'   追加
RankKey.before('0V');             // '0F'   插到最前
RankKey.sequence(4);              // ['0V', '0W', '0X', '0Y'] 重新压紧一列
```

字母表顺序与 ASCII 一致，所以比较就是普通文本顺序。键永不以 `0` 结尾——这是它下方永远还有空间的原因；`between` 宁可抛错，也不返回排序错误侧的键。

## 筛选视图

```dart
final BoardQuery view = const BoardQuery()
    .toggleLabel('bug')          // 一个标签 = OR
    .toggleLabel('design')       // 两个标签 = AND
    .withDue(DueFilter.thisWeek)
    .withSort(BoardSort.dueDate);

controller.setQuery(view);
```

- 文本按空格切词，每个词都必须出现在标题、备注、负责人或标签名里。
- 高亮区间在**原字符串**上匹配，所以"小写后长度会变"的标题（如 `İstanbul`）也能高亮正确的字符。
- 截止日期分组是日历日而不是时长；每周从周一开始，按日历日编号比较，所以夏令时不会算错。

## 哪些是演示、哪些要你自己接

*Lumen Notes* 看板与那 240ms 的"请求"都是本地的：没有网络请求、密钥或账号，改动只存在内存里，重启就恢复。持久化、同步、冲突合并与登录由你实现——控制器不可变的快照和类型化结果就是接入点，包内 README 逐项说明了。

## 运行要求

- Flutter 3.35 或更新（实测 3.50.0 / Dart 3.14.0）
- Dart SDK >= 3.9.0 < 4.0.0
- 无第三方依赖
- 不含 `android/` 与 `ios/` 目录：先用你的包名 `flutter create`，再把 `lib/` 与 `pubspec.yaml` 覆盖进去

## 授权

商业授权：可在无限个应用中使用源码、修改、闭源发布；不得转售或公开源码本身。详见 [`LICENSE-COMMERCIAL.md`](LICENSE-COMMERCIAL.md)。

## 购买

- Gumroad — $1.90：https://stephencolor.gumroad.com/l/flutter-boardforge-kit?utm_source=github&utm_medium=repo&utm_campaign=flutter-boardforge-kit
- Codester — $15：https://www.codester.com/items/78291/boardforge-kit-flutter-kanban-board-engine
- 系列其余九款：https://www.codester.com/StephenColor

## 已验证测试与已修 Bug 日志

- **测试套件 —— 292 项测试：通过 292、跳过 0、失败 0。** `flutter analyze`：无问题（Flutter 3.50.0 / Dart 3.14.0 实测）。
- **测试全绿之后才抓出并修掉的真 Bug：1 个** —— 演示入口 · 时钟。
- **Bug 日志摘录（据审计记录译出）：**

> 缺少 lib/main.dart，且 BoardDemoApp() 在 debug 下触发断言；唯一合法的无控制器调用还会把时钟冻住。在受审的七款套件里，看板引擎本身是最干净的一支。

以上数字与公开的 [2026 归档站](https://stephencolor.github.io/ios-flutter-2026-archive/) 一致：十款 Flutter 套件合计 1,731 项测试、20 个真 Bug（2026 年 12 月审计）。

## 已知局限 / 不在范围内

- **本仓库是展示页，不是商品本身。** 这里只有 README、授权与截图；完整源码（`lib/` 与 292 项测试）在付费压缩包里。本仓没有任何 `.dart` 文件。
- **技术栈与要求：** Flutter 3.35+（Flutter 3.50.0 / Dart 3.14.0 实测），Dart SDK >= 3.9.0 < 4.0.0；零第三方依赖。
- **演示是本地内存态。** *Lumen Notes* 看板与它 240 ms 的「fetch」不发起任何网络请求，不需要密钥或账号；改动只存在内存里，重启 App 即还原。
- **不含持久化、同步、冲突解决与登录认证** —— 控制器不可变的快照和带类型的结果就是接入它们的接缝，下载包里的 README 逐个说明了这些接缝。
- **不含 `android/` 与 `ios/` 目录：** 用自己的包名跑 `flutter create`，再把 `lib/` 与 `pubspec.yaml` 拷进去。

## 购买前须知（FAQ）

**压缩包里有什么？买之前能先试用吗？**
Gumroad 压缩包里是完整源码（`lib/`）、292 项测试、截图、中英文 README、`CHANGELOG.md` 与商业授权。买前可以先[点开系列演示页的在线演示](https://stephencolor.github.io/flutter-ai-starter-kit/#kanban)：拖卡片、把 WIP 泳道塞满、批量移动再撤销 —— 无需安装。

**拿到的是什么授权？能用在客户项目里吗？**
商业授权，一次买断：可用于不限数量的自营 App 与客户项目，可修改、可闭源发布；不得转售或再次发布源码本身。完整条款见 `LICENSE-COMMERCIAL.md`。

**退款、支付方式和全家桶怎么算？**
30 天退款保证 —— 回复 Gumroad 收据即可退款。Gumroad 结账目前仅支持银行卡付款，结账页不提供 PayPal。也可以看 [Flutter Production Suite 全家桶](https://stephencolor.gumroad.com/l/flutter-production-suite?utm_source=github&utm_medium=repo&utm_campaign=flutter-boardforge-kit)：十款一起 **$14.90**（单买合计 $19.00）。

---

## Flutter Production Suite 全家桶

十款零依赖 Flutter 套件，合计 1,731 项测试。本仓是其中之一——[10-in-1 全家桶](https://stephencolor.gumroad.com/l/flutter-production-suite?utm_source=github&utm_medium=repo&utm_campaign=flutter-boardforge-kit) 一次拿到全部十款，**$14.90**，逐款单买则要 $19.00。

<p align="center">
  <a href="https://stephencolor.gumroad.com/l/flutter-production-suite?utm_source=github&utm_medium=repo&utm_campaign=flutter-boardforge-kit">
    <img src="showcase/series-cover-1280x720.png" alt="Flutter Production Suite 十款套件" width="880">
  </a>
</p>

| # | 套件 | 它解决什么 |
|---|------|-----------|
| 01 | [AI Starter Kit](https://github.com/StephenColor/flutter-ai-starter-kit) | 流式 AI 对话 + 订阅付费墙 |
| 02 | [VoiceMode Kit](https://github.com/StephenColor/flutter-voice-mode-kit) | 全屏语音助手：波形、聆听与打断 |
| 03 | [StreamKit](https://github.com/StephenColor/flutter-streaming-markdown-kit) | 流式 Markdown 聊天界面：代码块与工具调用卡片 |
| 04 | [PaywallFlow Kit](https://github.com/StephenColor/flutter-paywall-flow-kit) | 六套付费墙与试用漏斗，共用一套购买状态机 |
| 05 | [SyncSpool Kit](https://github.com/StephenColor/flutter-syncspool-kit) | 离线优先同步队列与同步状态 UI |
| 06 | [FirstRun Kit](https://github.com/StephenColor/flutter-firstrun-kit) | 首启引导、权限预热与聚光灯导览 |
| 07 | [FormCraft Kit](https://github.com/StephenColor/flutter-formcraft-kit) | 多步向导表单：异步校验、分支与草稿续填 |
| 08 | [PaletteKit](https://github.com/StephenColor/flutter-palette-kit) | 命令面板：模糊搜索、排序与标签分面 |
| 09 | [SlotForge Kit](https://github.com/StephenColor/flutter-slotforge-kit) | 预约时段、日程与跨时区墙钟时间 |
| 10 | **BoardForge Kit**（本套件） | 看板引擎：分数排序键、WIP 上限、批量撤销 |

每个仓库的授权一致：可用于任意数量的 App、可修改、可闭源发布。购买全家桶拿到的是同样的十个包，
外加一份总览 README 和一个列明每款版本与测试数的清单。
