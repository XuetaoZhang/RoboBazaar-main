## 目标
- 不改变现有页面画风/布局结构与交互流程，只做“响应式收敛”与“排版对齐”修复。
- 同时对照 PRD（排除接口/真实支付实现）列出尚未实现的交互/内容点。

## 1) 小屏高度溢出：底部按钮不可见/不可点
**原因定位**（当前实现）：
- `.rb-console` 固定 `height: 100vh` 且 `overflow: hidden`，一旦内容总高度 > 视口，底部会被裁切。
- `.app-container` 目前 `height: 95vh` + `padding/gap` + `status-banner` + `video` 的 `max-height: 60vh`，在笔记本小屏（尤其高度 768/800 以下）很容易把 `controls-deck` 挤出可视区。

**修复策略（不改布局，只做响应式约束）**：
- 增加针对小高度屏幕的 media query（例如 `@media (max-height: 820px)`）：
  - 降低 `.app-container` 的垂直压力：减小 `padding` 与 `gap`（保留左右留白但更紧凑）。
  - 降低 `status-banner` 的 padding / 字号占用。
  - 进一步收敛视频高度：用 `clamp()` 或降低 `max-height`（例如 46–52vh），保证 `controls-deck` 永远在视口内。
  - 为 `.col-center`/`.video-card` 补齐 `min-height: 0`（避免 flex 子项撑破）。

实现文件：主要改 [globals.css](file:///d:/hks/RoboBazaar-main/RoboBazaar-main/app/globals.css)

## 2) 右侧 Platform Metrics 两个数字不在同一水平线
**原因定位**：
- 两个 label 文案长度不同（`Total Robots Rescued` 更长）在窄宽时会折行，导致数值行被顶下去，从而两列数字不在同一高度。

**修复策略（只改 CSS，不改结构）**：
- 给 `.stat-label` 增加统一的最小高度（例如 `min-height: 32px` 或按两行高度设置），确保两列 label 占用一致。
- 让 `.stat-value-lg` 用 `display: flex; align-items: baseline;`，保证带单位/不带单位的基线一致。

实现文件：主要改 [globals.css](file:///d:/hks/RoboBazaar-main/RoboBazaar-main/app/globals.css)

## 3) 对照 PRD（排除接口/真实支付）尚未实现的交互/内容点（先给结论，不改代码）
- **控制面板备用动作**：PRD 4.3 提到 `Reset Robot` 或 `Confirm Human Assistance`，当前只实现了 `Reset Robot`，缺少备用按钮与对应交互。
- **更严格的状态字段语义**：PRD 4.1 的失败类型枚举是 `stuck / drop / grasp_failed`；当前 UI 已展示失败类型，但仍有进一步贴合空间（例如 active 时显示为空/none 的规范化呈现，属于内容细节）。
- **Demo 友好“关键状态可见”**：目前所有关键状态可见，但在小屏溢出问题未修复前，会导致关键按钮不可见，这属于 PRD 7 的“关键状态必须看得见”的未满足点（本次将一起修复）。

## 交付物
- CSS 响应式修复：小屏不裁切，底部按钮可见可点。
- Metrics 对齐修复：两列数字同一基线/同一水平线。
- PRD 交互缺口清单：仅说明，不改代码。
