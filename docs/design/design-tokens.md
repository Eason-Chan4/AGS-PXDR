# 设计令牌

| 项目 | 内容 |
|---|---|
| 文档编号 | AGS-PXDR-DESIGN-002 |
| 版本 | 1.0.0 |
| 状态 | 首版（随 UI v1.0；单文件 + 本表口径，不建 Figma Team library） |
| 更新日期 | 2026-12-20 |
| 适用范围 | AGS_PXDR 桌面端 UI 的颜色、字体、间距、圆角、阴影与渐变令牌 |
| 维护 / Owner | UI 设计师（@crownmoch） |
| 依据 | `docs/development-standards.md` §3.3、§3.5、§11.2、§11.4；ADR-0006；UI v1.0 的 `设计系统/组件与令牌` 页 |
| 关联文档 | [设计系统入口](./README.md)、[组件映射](./component-map.md)、[图标映射](./icon-map.md) |

## 摘要

本表是 UI v1.0 的设计令牌口径与 CSS 变量建议映射。设计稿中的色板、字号、间距、圆角、阴影以 `设计系统/组件与令牌` 页为准；前端只能引用令牌，不得硬编码十六进制色值或魔法 `px`。

**当前状态**：UI v1.0 以 SVG 导入的静态设计稿交付。本项目只维护一份 Figma 设计文件，组件与色板可在 `设计系统/组件与令牌` 页直接查看；规范取值以本表与 [component-map.md](./component-map.md) 为准。**按 2026-12-20 组长意见，不建立独立的 Figma Team library / 组件库；Figma Variables 不作本版要求**。代码侧 `src/styles/tokens.css` / `tokens.json` 由前端按本表落地。

## 目录

1. 命名约定
2. 颜色令牌
3. 字体与排版令牌
4. 间距与布局令牌
5. 圆角、阴影与渐变令牌
6. 使用与变更规则
7. 变更记录

## 1. 命名约定

- 令牌采用分层小写命名：`<类别>/<语义>/<变体>`，如 `color/brand/primary`、`font/size/body`、`space/16`、`radius/lg`。
- CSS 变量采用 `--<令牌路径，斜杠换连字符>`，如 `color/text/primary` → `--color-text-primary`。
- 语义优先级：优先按用途命名（`color/text/primary`），不按外观命名；状态色必须成组提供底色/边线/深色文字，避免对比度不足。
- 禁止在组件中新增未登记的近色、近似字号或圆角；缺令牌时由 UI 设计师评审后补入本表。

## 2. 颜色令牌

### 2.1 品牌、背景与表面

| 令牌 | 值 | CSS 变量 | 用途 |
|---|---|---|---|
| `color/brand/primary` | `#34877E` | `--color-brand-primary` | 主按钮、进度、选中态、链接 |
| `color/brand/primary-soft` | `#DDEFEB` | `--color-brand-primary-soft` | 选中行、标签底、次要按钮底 |
| `color/brand/primary-deep` | `#235C56` | `--color-brand-primary-deep` | 主色上的深文字、强调标题 |
| `color/brand/primary-mint` | `#7FCFC4` | `--color-brand-primary-mint` | 渐变起点、辅助图形 |
| `color/bg/page-start` | `#F8FDFC` | `--color-bg-page-start` | 页面渐变起点 |
| `color/bg/page-end` | `#E2F2EE` | `--color-bg-page-end` | 页面渐变终点 |
| `color/surface/default` | `#FFFFFF` | `--color-surface-default` | 面板、输入、弹窗 |
| `color/surface/soft` | `#ECF8F5` | `--color-surface-soft` | 次级卡片底、加载占位 |
| `color/surface/glass` | `#FFFFFF` @ 74% | `--color-surface-glass` | 雾面玻璃面板（实际透明度按组件） |
| `color/border/default` | `#D8EAE6` | `--color-border-default` | 分隔线、输入边框 |
| `color/border/subtle` | `#E7F2EF` | `--color-border-subtle` | 弱分隔线 |
| `color/overlay/image` | `#0A2424` | `--color-overlay-image` | 影像区深色底、遮罩（透明度按状态） |

### 2.2 文字与状态色

| 令牌 | 值 | CSS 变量 | 用途 |
|---|---|---|---|
| `color/text/primary` | `#15302C` | `--color-text-primary` | 主文字 |
| `color/text/secondary` | `#4B6A65` | `--color-text-secondary` | 次要文字、正文 |
| `color/text/tertiary` | `#7B9692` | `--color-text-tertiary` | 辅助标签 |
| `color/text/faint` | `#A4BDB9` | `--color-text-faint` | 占位、极弱说明（不得承载必须信息） |
| `color/text/inverse` | `#FFFFFF` | `--color-text-inverse` | 深色影像/主按钮上的文字 |
| `color/status/success` | `#2F8B63` | `--color-status-success` | 存在、通过、已确认 |
| `color/status/success-soft` | `#E0F2E8` | `--color-status-success-soft` | 成功状态底 |
| `color/status/success-line` | `#B9E2CD` | `--color-status-success-line` | 成功状态边框 |
| `color/status/success-deep` | `#1F6B4B` | `--color-status-success-deep` | 成功标签文字（保证对比度） |
| `color/status/warning` | `#AD761C` | `--color-status-warning` | 草稿、待核对、警告 |
| `color/status/warning-soft` | `#FAF0DC` | `--color-status-warning-soft` | 警告底 |
| `color/status/warning-line` | `#EAD3A2` | `--color-status-warning-line` | 警告边框 |
| `color/status/warning-deep` | `#7A5212` | `--color-status-warning-deep` | 警告文字 |
| `color/status/error` | `#B2564C` | `--color-status-error` | 失败、错误、低置信 |
| `color/status/error-soft` | `#F7E7E3` | `--color-status-error-soft` | 错误底 |
| `color/status/error-line` | `#F0D2CC` | `--color-status-error-line` | 错误边框 |
| `color/status/error-deep` | `#8A3A32` | `--color-status-error-deep` | 错误文字 |
| `color/status/info` | `#3D82B3` | `--color-status-info` | 信息、分析中、已审阅 |
| `color/status/info-soft` | `#E5F0F9` | `--color-status-info-soft` | 信息底 |
| `color/status/info-line` | `#BFD9EE` | `--color-status-info-line` | 信息边框 |
| `color/status/info-deep` | `#2C5E86` | `--color-status-info-deep` | 信息文字 |
| `color/accent/gold` | `#A9874F` | `--color-accent-gold` | 少量辅助强调（非必须语义） |

### 2.3 与 `设计系统/组件与令牌` 页色板短名的对应

| 组件页显示名 | 规范令牌 |
|---|---|
| Primary | `color/brand/primary` |
| Primary Soft | `color/brand/primary-soft` |
| Surface | `color/surface/default` |
| Ink | `color/text/primary` |
| Ink 2 | `color/text/secondary` |
| Ink 3 | `color/text/tertiary` |
| Success | `color/status/success` |
| Warning | `color/status/warning` |
| Error | `color/status/error` |
| Info | `color/status/info` |

> 本版以左列「规范令牌」为代码与文档口径；组件页短名只作为色板示意。若后续评审决定引入 Figma Variables，直接沿用左列规范令牌。

## 3. 字体与排版令牌

| 令牌 | 值 | CSS 变量 | 用途 |
|---|---|---|---|
| `font/family/sans` | `Inter, "Noto Sans SC", "Microsoft YaHei", sans-serif` | `--font-family-sans` | 全站中英文与数字；报告正文同族 |
| `font/weight/regular` | `400` | `--font-weight-regular` | 正文、辅助 |
| `font/weight/medium` | `500` | `--font-weight-medium` | 标签、次要正文 |
| `font/weight/semibold` | `600` | `--font-weight-semibold` | 小标题、按钮 |
| `font/weight/bold` | `700` | `--font-weight-bold` | 标题、强调 |
| `font/weight/extrabold` | `800` | `--font-weight-extrabold` | 数据大字、页标题 |
| `font/size/display` | `26px` | `--font-size-display` | 关键数据、数字大字（如 23/47） |
| `font/size/h1` | `20px` | `--font-size-h1` | 页面/面板标题 |
| `font/size/h2` | `17px` | `--font-size-h2` | 分区标题 |
| `font/size/h3` | `14px` | `--font-size-h3` | 树分组、强调文本 |
| `font/size/body` | `12.5px` | `--font-size-body` | 报告正文、表单正文 |
| `font/size/caption` | `11px` | `--font-size-caption` | 辅助说明、标签 |
| `font/size/micro` | `9.5px` | `--font-size-micro` | 大写英文标签、极辅助信息 |
| `font/line-height/display` | `34px` | `--font-line-height-display` | 数据大字 |
| `font/line-height/h1` | `28px` | `--font-line-height-h1` | 标题 |
| `font/line-height/h2` | `24px` | `--font-line-height-h2` | 分区标题 |
| `font/line-height/body` | `20px` | `--font-line-height-body` | 正文 |
| `font/line-height/report` | `21px` | `--font-line-height-report` | 英文报告正文（09/01） |
| `font/line-height/caption` | `16px` | `--font-line-height-caption` | 辅助信息 |
| `font/tracking/label` | `2.4px` | `--font-tracking-label` | 英文全大写标签（FINDINGS / STC / IMAGING） |

### 排版层级速查

| 角色 | 字号 / 字重 | 行高 | 说明 |
|---|---|---|---|
| 数据大字 | 26 / 800 | 34 | 统计数字、计数 |
| 页面/面板标题 | 20 / 700 | 28 | 「结构化结果」「报告」等 |
| 分区标题 | 17 / 700 | 24 | 13 页规范示例 |
| 树分组 | 14–16 / 700 | 22 | 组名、层级标题 |
| 正文 | 12.5 / 500 | 20（报告 21） | 报告、输入内容 |
| 辅助 | 11 / 500 | 16 | 说明、计数 |
| 英文标签 | 9.5 / 600 | 14 | 字距 2.4；全大写 |

> 设计稿中存在的局部字号/字重（12、13、14.5、15、16 等）是组件级细化值；新增或大面积改动须先在 [设计系统入口](./README.md) 评审并合并到上述层级。

## 4. 间距与布局令牌

| 令牌 | 值 | CSS 变量 | 用途 |
|---|---|---|---|
| `space/4` | `4px` | `--space-4` | 最小间距、图标与文字 |
| `space/8` | `8px` | `--space-8` | 标签间距、紧凑控件 |
| `space/12` | `12px` | `--space-12` | 控件内部间距 |
| `space/16` | `16px` | `--space-16` | 常用块间距 |
| `space/20` | `20px` | `--space-20` | 面板间距 |
| `space/24` | `24px` | `--space-24` | 区块间距 |
| `space/28` | `28px` | `--space-28` | 面板内边距 |
| `space/32` | `32px` | `--space-32` | 大区块间距 |
| `space/40` | `40px` | `--space-40` | 页面边距 |
| `layout/topbar-height` | `64px` | `--layout-topbar-height` | 顶栏高度 |
| `layout/page-margin` | `40px` | `--layout-page-margin` | 主内容左右边距 |
| `layout/panel-gap` | `20px` | `--layout-panel-gap` | 三栏面板间距 |
| `layout/panel-padding` | `28px` | `--layout-panel-padding` | 面板内边距 |
| `layout/panel-width-wide` | `800px` | `--layout-panel-width-wide` | 影像面板宽 |
| `layout/panel-width-narrow` | `500px` | `--layout-panel-width-narrow` | STC / 报告面板宽 |
| `layout/content-top` | `160px` | `--layout-content-top` | 主内容区起点 y |

## 5. 圆角、阴影与渐变令牌

| 令牌 | 值 | CSS 变量 | 用途 |
|---|---|---|---|
| `radius/xs` | `8px` | `--radius-xs` | 小标签、微控件 |
| `radius/sm` | `14px` | `--radius-sm` | 中等标签、输入 |
| `radius/md` | `22px` | `--radius-md` | 卡片、区块 |
| `radius/lg` | `30px` | `--radius-lg` | 主面板 |
| `radius/pill` | `999px` | `--radius-pill` | 胶囊按钮、Chip |
| `shadow/card` | `0 10 30 rgba(95,124,120,0.09)` | `--shadow-card` | 面板/卡片柔和投影 |
| `gradient/page` | `linear-gradient(135deg,#F8FDFC 0%,#EDF8F5 55%,#E2F2EE 100%)` | `--gradient-page` | 页面背景 |
| `gradient/button` | `linear-gradient(135deg,#3E9086,#79C9BE)` | `--gradient-button` | 主按钮/Logo |
| `gradient/progress` | `linear-gradient(90deg,#7FCFC4,#9FD3E8)` | `--gradient-progress` | 进度条填充 |

> 组件级的局部圆角（按钮/输入 10–12、标签 13、弹窗/卡片 16–28）在首版中直接写在组件内；后续如引入 Figma Variables，按 `radius/*` 归并；如需要保留新档位，须先在此登记。

## 6. 使用与变更规则

- 颜色只能引用令牌；状态色必须同时配文字或图标（不能只靠颜色）。
- 状态文字使用 `*-deep` 令牌以保证浅色底上的对比度；禁用/占位使用 `color/text/faint`，不得用于必须理解的临床信息。
- 字号不得小于 micro（9.5px）承载关键信息；报告正文为英文，英文标签使用大写与 `font/tracking/label`。
- 新增/修改令牌：UI 设计师更新设计文件与令牌页 → 更新本文件与 [组件映射](./component-map.md) → 同一 PR 更新 `src/styles/tokens.css` / `tokens.json` 与视觉基线（开发规范 §3.5、§3.7）。本项目不建独立 Figma Team library。
- 禁止“近似色”“近似字号”替代；缺少令牌时先申请，不得自创。
- 令牌不得包含 PHI、患者信息或密钥；演示数据使用合成/脱敏数据。

## 7. 变更记录

| 版本 | 日期 | 变更 | 作者 |
|---|---|---|---|
| 1.0.0 | 2026-12-20 | 首版：从 UI v1.0 组件与令牌页整理出完整令牌表与 CSS 变量映射 | UI 设计师 |
