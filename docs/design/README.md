# UI 设计系统

| 项目 | 内容 |
|---|---|
| 文档编号 | AGS-PXDR-DESIGN-001 |
| 版本 | 1.0.0 |
| 状态 | 首版（随 UI v1.0 交付；待评审） |
| 更新日期 | 2026-12-20 |
| 适用范围 | AGS-PXDR 桌面端 UI 设计系统、Figma 文件组织、设计令牌、组件/图标映射、设计交付与 Figma 协作 |
| 维护 / Owner | UI 设计师（@crownmoch） |
| 依据 | `docs/development-standards.md` §3.3–3.8、§11.2、§11.4；ADR-0002；ADR-0006；《项目计划书 V1.0》§4.1–4.7、§7.3；2026-12-18 组长评审意见 |
| 关联文档 | [设计令牌](./design-tokens.md)、[组件映射](./component-map.md)、[图标映射](./icon-map.md)、[figwright 排障](./figwright-troubleshooting.md)、[首版 UI 交付记录](./handoff-ui-v1.0.md) |

## 摘要

本目录是 AGS_PXDR UI 设计系统的唯一入口：记录 Figma 设计事实来源、文件与命名结构、设计令牌、组件与图标映射、设计交付流程和 figwright 排障。设计事实来源为 Figma；前端代码按设计稿实现，视觉/交互冲突按开发规范 §3.5 由 UI 设计师、前端与项目经理共同裁决。

**当前范围**：首版 UI v1.0（2026-12-18），10 个 Figma 页面、13 个画板，全部 1920×1080。覆盖 M1–M7 业务界面与一页设计系统规范（`设计系统/组件与令牌`）。本版不含真实患者影像或 PHI，演示数据均为合成/脱敏数据。

## 目录

1. 设计事实来源与版本
2. Figma 文件结构
3. 设计系统内容导航
4. 设计交付（Handoff）流程
5. 版本与变更
6. 当前状态与待办
7. 权限、隐私与安全
8. 前端协作工作内容
9. 参考

## 1. 设计事实来源与版本

| 项目 | 内容 |
|---|---|
| 设计文件 | `AGS-PXDR·UI设计稿 v1.0` |
| 版本 | v1.0（2026-12-18） |
| Figma 链接 | [AGS-PXDR·UI设计稿 v1.0](https://www.figma.com/design/2K70H6oDKXlawwf0BV6ADR/AGS-PXDR%C2%B7UI%E8%AE%BE%E8%AE%A1%E7%A8%BF-v1.0)（已迁入组长团队空间 `kingstong1227's team` / `Team folder`） |
| 团队文件夹 | [Team folder](https://www.figma.com/files/team/1697956129978189987/folder/680804502) |
| 本地交付副本 | `AGS-PXDR·UI设计稿 v1.0.fig` |
| 设计范围 | 10 页面 / 13 画板；主稿 1920×1080 |
| 设计负责人 | UI 设计师（@crownmoch） |

- **唯一事实来源**：Figma 决定视觉与交互；代码决定行为、数据与实现性能。设计稿与实现冲突时不得单方面“按实现改设计”，按开发规范 §3.5 记录并裁决。
- **安全边界**：Figma 只用于设计协作；严禁上传真实 DICOM、患者姓名、证件号、检查号、可识别影像或任何 PHI。演示影像为自绘合成图，患者使用脱敏 ID。
- **权限**：使用团队/项目空间并按最小权限分配 View/Edit；不得开启“任何人可查看”的公开链接。
- **版本命名**：Gate 或重大改版时按开发规范 §3.3 命名版本（如 `G2-FRG-end-to-end`）；已交付帧不直接覆盖，后续版本保留历史。

## 2. Figma 文件结构

按 2026-12-18 组长评审意见，文件采用**“一个业务模块/界面一个页面，同一界面的衍生状态放同一页”**的结构。Figma 内置页面 `Internal Only Canvas` 不属于业务页面，不计入下表。

| 页面 | 画板（Frame） | 原编号 | 所属模块 |
|---|---|---|---|
| `M3/工作台` | `M3/工作台/草稿态`、`M3/工作台/空态`、`M3/工作台/推理中`、`M3/工作台/异常态` | 01–04 | M3 诊断结果与报告展示 |
| `M5/病例库` | `M5/病例库/默认态` | 05 | M5 病例库与历史管理 |
| `M1/新建检查` | `M1/新建检查/导入` | 06 | M1 影像接入与预处理 |
| `M5/病例详情` | `M5/病例详情/默认态` | 07 | M5 病例库与历史管理 |
| `M4/报告编辑` | `M4/报告编辑/编辑态` | 08 | M4 医生审阅与编辑 |
| `M6/报告预览与导出` | `M6/报告预览与导出/已确认` | 09 | M6 报告预览与导出 |
| `M7/报告模板库` | `M7/报告模板库/默认态` | 10 | M7 系统配置与运行保障 |
| `M7/审核记录` | `M7/审核记录/默认态` | 11 | M7 系统配置与运行保障 |
| `M7/系统设置` | `M7/系统设置/默认态` | 12 | M7 系统配置与运行保障 |
| `设计系统/组件与令牌` | `设计系统/组件与令牌/规范` | 13 | 设计系统（跨模块） |

**命名规则**（开发规范 §3.3）：

- 页面 / Frame：`<模块>/<页面>/<状态>`；工作台页含 4 个状态，页面名只写到 `M3/工作台`，状态写在 Frame 名中。
- 组件：`<类别>/<名称>/<变体>`，如 `Button/Primary/Default`、`Tree/Node/Present`。
- 图标：`Icon/<名称>/Default`。
- 设计令牌：分层小写，如 `color/brand/primary`、`space/4`、`radius/md`。

**单文件原则（2026-12-20 组长确认）**：本项目只维护这一份 Figma 设计文件；组件、样式与令牌直接在该文件（`设计系统/组件与令牌` 页及各模块页）中查看，另以本目录文档作为规范。**不建立独立的 Figma Team library / 组件库**。

**与规范模板的差异记录**（§3.3 允许按实际调整但须在本 README 记录）：

- 本版按组长的业务模块页要求组织，未采用 `00 Cover / 01 Foundations / 02 Components / 03 Screens / 04 Prototypes / 05 Handoff / 99 Archive` 的页面模板。
- `01 Foundations` 与 `02 Components` 的内容当前合并为 `设计系统/组件与令牌` 页；颜色、字号、按钮、输入、标签、树节点、反馈、浮层、图标、间距圆角均在该页。
- `00 Cover`、`04 Prototypes`、`05 Handoff`、`99 Archive` 尚未建立；因此 figwright 暂不允许写入草稿页（见 [figwright 排障](./figwright-troubleshooting.md)）。

**模块覆盖说明**：M2 智能推理与结构化生成没有独立业务页面，其推理进度/空态/异常态由 `M3/工作台` 的三个状态承载（`空态`、`推理中`、`异常态`）。

## 3. 设计系统内容导航

| 文档 | 内容 |
|---|---|
| [design-tokens.md](./design-tokens.md) | 颜色、字体、字号、间距、圆角、阴影/渐变令牌与 CSS 变量映射 |
| [component-map.md](./component-map.md) | 设计组件 → React/AntD 组件映射、状态与复用说明 |
| [icon-map.md](./icon-map.md) | 图标名称、语义、使用位置与 Ant Design 对应图标 |
| [figwright-troubleshooting.md](./figwright-troubleshooting.md) | figwright 运行、版本、读写边界与常见问题 |
| [handoff-ui-v1.0.md](./handoff-ui-v1.0.md) | 首版 UI 交付（Handoff）记录 |

设计系统要点：

- **令牌优先**：颜色、字号、间距、圆角、阴影只能从设计令牌取值；新增令牌由 UI 设计师评审后补入。
- **状态完整**：默认、悬停、聚焦、禁用、加载、错误、空态；AI 输出常驻「AI 辅助 · 需医生审核」；临床警示不得弱化。
- **进度指示不重复**：影像加载只用一个大圆环（白色/浅色细轨道 + 品牌色实心弧、从 12 点顺时针增长）；STC 只使用线性进度条 + 状态 chip。同一区域不叠放第二个进度/加载指示器。
- **响应式目标**：1920×1080、1440×900、1280×800；当前首版仅完成 1920×1080 设计稿，另外两档的设计适配与验收待补。
- **可访问性**：状态不得只靠颜色区分（颜色 + 文字/图标）；交互控件需提供键盘焦点、禁用与对比度要求。

## 4. 设计交付（Handoff）流程

按开发规范 §3.4：

1. **设计完成自检**：令牌、全部状态、响应式、文案、图标与标注。
2. **标记可开发**：在 Figma 中标记 `Ready for dev`，并在 issue/PR 附 Frame 链接。
3. **交付说明**：使用 [`docs/templates/design-handoff.md`](../templates/design-handoff.md)，至少包含 Figma 链接、模块/页面范围、交互与状态、新增令牌/组件、资产与导出、目标分辨率、是否需临床确认。
4. **可行性确认**：前端 1 个工作日内确认可实现性；疑问在 Figma 评论/issue 提出。
5. **开发**：分支 `feat/ui-<module>-<short-desc>`；通过 figwright 读取设计上下文。
6. **UI 评审**：PR 附 Figma 链接、关键页面截图（1920/1440/1280）与视觉回归结果；UI 设计师给出 `UI approved` 或修改意见。
7. **合并**：CI + 代码评审 + UI 评审通过。
8. **合并后验证**：设计师在演示构建中复核；不一致开缺陷 issue。

首版交付记录见 [handoff-ui-v1.0.md](./handoff-ui-v1.0.md)。

## 5. 版本与变更

| 版本 | 日期 | 变更 | 说明 |
|---|---|---|---|
| v1.0 | 2026-12-18 | 首版 UI 交付：10 页面 / 13 画板 | 按业务模块拆页；工作台 4 状态同页；加载/进度指示去重；页面与 Frame 按 `模块/页面/状态` 命名 |
| docs v1.0.0 | 2026-12-20 | 建立 `docs/design/` 文档体系 | 随 UI v1.0 提交评审 |

2026-12-20 组长评审补充：本项目只维护单份设计文件，组件/令牌直接在设计文件与文档规范中查看，**不建 Figma Team library / 组件库**；并在本 README §8 明确前端协作工作内容。

- 设计稿变更：设计师先更新 Figma 版本与 `docs/design/`，再由前端按 `design_diff` 评估影响、新建 PR 与 UI 评审（§3.7）。
- 令牌变更：设计文件令牌页、本目录令牌表、代码令牌、组件与视觉基线在同一变更中同步；UI 设计师批准基线。
- 组件/图标新增或废弃：同步更新 [component-map.md](./component-map.md)、[icon-map.md](./icon-map.md)，并在 Figma 中标注。
- 已交付 Frame 不直接覆盖；需修改时新增版本并保留历史。

## 6. 当前状态与待办

| 项 | 状态 |
|---|---|
| UI v1.0 设计稿（10 页 / 13 画板 / 1920×1080） | 已完成并迁入组长团队空间；文件链接见 §1 |
| 业务模块页拆分与命名 | 已完成（按 2026-12-18 反馈） |
| 设计令牌口径 | 已建立文档，见 [design-tokens.md](./design-tokens.md) |
| 组件与令牌规范（单文件） | 已提供：设计文件 `设计系统/组件与令牌` 页 + 本目录文档；**不建独立 Figma Team library / 组件库** |
| `tokens.css` / `tokens.json` | 待补：前端按 [design-tokens.md](./design-tokens.md) 落地；不依赖 Figma Variables / Team library |
| 1440×900 / 1280×800 适配与截图 | 待补 |
| `Ready for dev` 标注 | 待补（团队空间与文件链接已补齐） |
| 00 Cover / 04 Prototypes / 05 Handoff / 99 Archive 页面 | 尚未建立，后续按需补 |
| figwright 写入草稿页 | 待 05 Handoff/Drafts 页面建立后开放；当前仅只读 |

> 以上“待补”项不得被理解为本版已验收；前端在实现前需与 UI 设计师确认。

## 7. 权限、隐私与安全

- Figma 文件进入团队空间后按最小权限分配；不得开启公开链接；外部协作者须经项目经理批准。
- 设计稿、截图、导出物不得含 PHI；演示影像使用合成/脱敏数据。
- 文档、PR、issue 中不得出现密钥、令牌、密码、真实患者影像。
- figwright 的读写边界见 [figwright-troubleshooting.md](./figwright-troubleshooting.md)；Agent 不得修改源稿、建立独立组件库或删除节点。

## 8. 前端协作工作内容

> 本节对应 2026-12-20 组长 PR 评审意见“需明确前端开发人员协作的工作内容”。分工边界：UI 负责视觉/交互规范与设计验收；前端负责实现与验证；后端/AI 负责接口与模型；组长/项目经理协调排期与团队空间能力。

| # | 工作内容 | 负责人 | 交付物 / 完成标准 | 当前状态 |
|---|---|---|---|---|
| F1 | 设计令牌落地：按 [design-tokens.md](./design-tokens.md)（本版以单文件设计稿 + 文档规范为准，不建 Figma Variables / Team library）维护 `src/styles/tokens.css` 与 `tokens.json`；组件不得硬编码颜色、字号/间距魔法值 | 前端接入；令牌文件 Owner 为 UI 设计师（CODEOWNERS） | `tokens.css` / `tokens.json` 入库且与令牌表一致；组件只引用令牌；PR 附检查 | 待前端确认/落地 |
| F2 | 组件映射确认与实现：按 [component-map.md](./component-map.md) 实现 React 18 + TypeScript + Ant Design 5 基础/业务组件及全部状态；组件名或 API 变化同步改映射表 | 前端实现；UI 设计师评审 | 组件实现 + 默认/悬停/聚焦/禁用/加载/错误/空态；映射表更新 | 待前端确认 |
| F3 | 响应式实现与验证：1920×1080、1440×900、1280×800；1280 宽不得横向滚动；Electron 窗口缩放稳定 | 前端实现；UI 设计师提供适配规范并验收 | 三档截图、视觉回归结果、无横向滚动 | 前端实现待开始；三档设计适配稿待补 |
| F4 | 关键状态机与业务规则：`草稿 → 已审阅 → 已确认`（锁定）、AI 常驻标识、`空值 ≠ 不存在 ≠ false`、树/报告一致性提示、锁定后只读、加载/进度不重复 | 前端实现；后端/AI 按接口配合 | 实现并测试；PR 附验证证据 | 待开发 |
| F5 | 可访问性与键盘：焦点顺序、`focus-visible`、图标按钮可访问名称、对比度、`prefers-reduced-motion`、Ctrl/Cmd+S 保存、Ctrl/Cmd+Enter 提交 | 前端实现；UI 设计师复核 | 键盘/读屏/对比度检查记录 | 待开发 |
| F6 | Handoff 可行性确认：前端在 1 个工作日内确认可实现性；重点是影像 `ViewerCanvas`（Qt+OpenGL）与 React 的边界、树/富文本方案 | 前端负责人 | 在 Figma/issue/PR 回复确认并同步到 handoff | 待确认 |
| F7 | figwright 读取设计上下文：使用 `get_design_context`、`token_map`、`component_map`、`icon_map`、`design_diff`（只读）；不得修改源稿 | 前端 / Agent 操作 | 读取记录；PR/issue 说明；不覆盖设计稿 | 待前端开始读取（Figma 链接已补） |
| F8 | 视觉回归基线：关键页面纳入 Playwright 视觉回归；差异由 UI 设计师确认 | 前端 + 测试；UI 设计师确认 | 回归基线、结果、UI 确认记录 | 待开发 |

**设计侧继续补（非前端）**：1440×900 / 1280×800 设计适配稿、`00 Cover / 04 Prototypes / 05 Handoff / 99 Archive` 页面、`Ready for dev` 标注、figwright 草稿页（`05 Handoff/Drafts`）。Figma 团队空间与文件链接已补齐；**不建独立 Figma Team library / 组件库**。

**需要组长协调**：确认前端负责人与排期；若后续方案变更为需要独立组件库或 Figma Variables，另行评审。

## 9. 参考

- [`docs/development-standards.md`](../development-standards.md) §3.3–3.8、§11.2、§11.4
- [`docs/adr/0002-application-tech-stack.md`](../adr/0002-application-tech-stack.md)
- [`docs/adr/0006-ui-design-system-and-figma-workflow.md`](../adr/0006-ui-design-system-and-figma-workflow.md)
- [`docs/templates/design-handoff.md`](../templates/design-handoff.md)
- 《AGS_PXDR 项目计划书 V1.0》§4.1–4.7、§7.3
- 2026-12-18 组长评审意见（Figma 业务模块分页、加载/进度去重）
