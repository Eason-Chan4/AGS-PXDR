# 组件映射

| 项目 | 内容 |
|---|---|
| 文档编号 | AGS-PXDR-DESIGN-003 |
| 版本 | 1.0.0 |
| 状态 | 首版（随 UI v1.0；代码组件以实际前端实现为准） |
| 更新日期 | 2026-12-20 |
| 适用范围 | Figma 设计组件规范 → React 18 / TypeScript / Ant Design 5 组件映射 |
| 维护 / Owner | UI 设计师（@crownmoch） |
| 依据 | `docs/development-standards.md` §3.5、§11.2、§11.4；ADR-0002；ADR-0006；UI v1.0 的 `设计系统/组件与令牌` 页 |
| 关联文档 | [设计系统入口](./README.md)、[设计令牌](./design-tokens.md)、[图标映射](./icon-map.md) |

## 摘要

本表定义 UI v1.0 的组件规范名、对应 Figma 位置、建议的代码组件名与 Ant Design 5 基础组件。代码组件列是**首版建议名**；仓库前端目录尚未建立，实现时由前端在 PR 中确认并同步本表。所有组件必须遵守：**优先复用 Ant Design 5**；状态至少覆盖默认、悬停、聚焦、禁用、加载、错误、空态；AI 输出必须带「AI 辅助 · 需医生审核」。

**当前限制**：本项目只维护一份 Figma 设计文件，**不建立独立的 Figma Team library / 组件库**；设计文件中的组件以 `设计系统/组件与令牌` 页及各模块页的视觉规范呈现，无需拆成独立 Component Set。组件规范由设计文件与本表共同定义；本表的 Figma 名是设计文件与代码实现应采用的规范名。

## 1. 约定

- 组件命名（开发规范 §3.3）：`<类别>/<名称>/<变体>`，如 `Button/Primary/Default`、`Tree/Node/Present`。
- 代码组件名采用 PascalCase；AntD 组件直接复用，不重复造轮子。
- **禁止**在前端硬编码颜色、间距、圆角；使用 [design-tokens.md](./design-tokens.md) 的令牌。
- 所有状态和变体都必须来自设计稿；没有设计依据的新状态先提 issue/评审。
- 组件 API 变更（props、事件、变体）须在 UI 与代码两侧同时更新本表并在同一 PR 中记录。

## 2. 基础控件映射（Ant Design 5）

| Figma 规范名 | 建议代码组件 | AntD 基础 | 设计稿状态 / 备注 |
|---|---|---|---|
| `Button/Primary/Default` | `AppButton` | `Button` | primary / secondary / ghost / danger；默认、hover、active、focus-visible、disabled、loading |
| `Button/Icon/Default` | `IconButton` | `Button`（text / circular） | 顶栏图标按钮；≥32px 点击区；带 aria-label |
| `Input/Text/Default` | `TextField` | `Input` | 默认、聚焦、错误、禁用；错误下显示原因 |
| `Input/Search/Default` | `SearchInput` | `Input`（prefix search） | 搜索框；无结果给空态 |
| `Input/TextArea/Default` | `TextareaField` | `Input.TextArea` | 审阅备注；0/200 计数；超限禁用 |
| `Select/Single/Default` | `SelectField` | `Select` | 下拉选择；支持搜索的选项按需开启 |
| `Checkbox/Default` | `CheckboxField` | `Checkbox` | 仅显示阳性等布尔选项 |
| `Radio/Default` | `RadioField` | `Radio.Group` | 正侧位、性别、选项切换 |
| `Switch/Default` | `SwitchControl` | `Switch` | 开关；带文字标签，不只靠颜色 |
| `Slider/Default` | `SliderControl` | `Slider` | 窗宽/窗位、阈值；显示当前数值 |
| `Segmented/Default` | `SegmentedControl` | `Segmented` | 正位/侧位、原图/预处理、页签；禁止与额外进度环重复 |
| `Tabs/Default` | `TabBar` | `Tabs` | 模板编辑/版本历史等；当前项必须可辨 |
| `Tag/Status/Default` | `StatusChip` | `Tag`（自定义） | 存在/不存在/待核对/空值、草稿/已审阅/已确认/已锁定；颜色 + 文案 + 圆点 |
| `Badge/Ai/Default` | `AiBadge` | `Tag`（自定义） | 「AI 辅助 · 需医生审核」；**常驻、不可关闭** |
| `Progress/Linear/Default` | `ProgressBar` | `Progress`（line） | STC / 置信度；显示数值；不使用魔法颜色 |
| `Loader/Ring/Default` | `LoaderRing` | `Progress`（circle）或自定义 | 影像加载大圆环：白色/浅色细轨道 + 品牌色实心弧（12 点顺时针）；**不用 stroke-dasharray**（见 §5） |
| `Modal/Confirm/Default` | `ConfirmDialog` | `Modal` / `Modal.confirm` | 二次确认；危险操作主按钮在右；ESC/遮罩行为按危险级别 |
| `Toast/Default` | `AppToast` | `message` / `notification` | success / error / info；3–5 秒消失，不挡操作，最多 3 条 |
| `Tooltip/Default` | `AppTooltip` | `Tooltip` | 解释图标、状态、置信度；不承载必须信息 |
| `Dropdown/Menu/Default` | `ActionMenu` | `Dropdown` | 报告「···」更多菜单、用户菜单；点外/ESC 关闭；键盘可导航 |
| `Empty/Default` | `EmptyState` | `Empty` + 自定义 | 图标 + 原因 + 下一步主操作；禁止只写「暂无数据」 |
| `Skeleton/Default` | `SkeletonBlock` | `Skeleton` | 加载时占位，尺寸与真实内容一致，不放假数据 |
| `Alert/Banner/Default` | `BannerAlert` | `Alert` | 信息、警告、错误；错误须给重试 |
| `Pagination/Default` | `Pagination` | `Pagination` | 页码、每页条数、总数；切换后回顶部 |

## 3. 业务组件映射

### 3.1 全局框架

| Figma 规范名 | 建议代码组件 | AntD 基础 | 说明 |
|---|---|---|---|
| `Shell/TopBar/Default` | `TopBar` | Layout.Header + Menu + Dropdown + Avatar + Badge | 高 64px；品牌、五个主导航、患者条、模型/GPU、通知与帮助 |
| `Shell/NavTabs/Default` | `NavTabs` | Menu（horizontal）/ Tabs | 工作台 / 病例库 / 报告模板 / 审核记录 / 系统设置；当前项高亮 |
| `Shell/PatientInfoBar/Default` | `PatientInfoBar` | 自定义（Descriptions） | 病例号 / 患者脱敏 ID / 检查日期 / 模态；无病例显示占位；**绝不显示原始姓名/证件号** |
| `Shell/ModelStatus/Default` | `ModelStatus` | Badge + Tag | 就绪 / 加载中 / 离线 / 异常；离线时推理禁用并说明原因 |
| `Shell/UserMenu/Default` | `UserMenu` | Dropdown + Avatar | 头像、姓名、科室、菜单；不显示真实患者信息 |
| `Shell/ActionBar/Default` | `ActionBar` | Space + Button | 导入影像、开始/重新推理、保存草稿、提交审阅；状态机驱动禁用 |
| `Shell/StatusBar/Default` | `StatusBar` | 自定义 | 本地运行提示（锁定图标）、自动保存、模型/AUDIT 状态 |
| `Shell/Breadcrumb/Default` | `Breadcrumb` | Breadcrumb | 当前路径可点击返回上级 |

### 3.2 影像区（M1 / M3）

| Figma 规范名 | 建议代码组件 | AntD 基础 | 说明 |
|---|---|---|---|
| `Imaging/Panel/Default` | `ImagePanel` | Card / Layout | 影像面板容器；有影像/空/加载/失败 |
| `Imaging/Viewer/Default` | `ViewerCanvas` | 无（Qt+OpenGL 封装） | 窗宽窗位、缩放、平移、适配；不写回原文件；与 STC 节点/ROI 联动 |
| `Imaging/ModeSwitch/Default` | `ModeSwitch` | Segmented | 正位 / 侧位；切换保持/重置视图按设置 |
| `Imaging/ViewSourceSwitch/Default` | `ViewSourceSwitch` | Segmented | 带「视图源」标签；原图 / 预处理；切换保持缩放平移 |
| `Imaging/WindowPresetGroup/Default` | `WindowPresetGroup` | Segmented | 肺窗 / 纵隔窗 / 骨窗；手动调整后转为自定义 |
| `Imaging/WindowControl/Default` | `WindowControl` | Slider + InputNumber | 窗宽（W）/ 窗位（L）；实时更新；双击恢复默认 |
| `Imaging/QualityBadge/Default` | `QualityBadge` | Tag | 质量检查通过/警告/失败；失败给出原因 |
| `Imaging/RoiMarker/Default` | `RoiMarker` | 自定义 Canvas/SVG | 病灶标注；与树节点双向定位；可开关 |
| `Imaging/ZoomControl/Default` | `ZoomControl` | Button group | 缩小 / 100% / 放大 |
| `Imaging/FitButton/Default` | `FitButton` | Button | 适配窗口 |
| `Imaging/InfoButton/Default` | `InfoButton` | Button + Tooltip/Popover | DICOM/预处理说明、模型/模板版本信息 |
| `Imaging/ImageOverlay/Default` | `ImageOverlay` | 自定义 | 深色遮罩、加载环、进度文案；加载中禁用图像工具但保留查看 |

### 3.3 结构化结果 STC（M2 / M3）

| Figma 规范名 | 建议代码组件 | AntD 基础 | 说明 |
|---|---|---|---|
| `Stc/Panel/Default` | `StcPanel` | Card | 结构化结果容器 |
| `Stc/HeaderProgress/Default` | `StcHeaderProgress` | Progress（line）+ StatusChip | 状态 chip（尚未开始/分析中/部分失败/分析完成）+ 线性进度条 + 已评估计数；**不再放第二个圆环** |
| `Stc/Search/Default` | `StcSearch` | Input（prefix search） | 搜索节点、肺叶或属性；无结果给空态 |
| `Stc/FilterSwitch/Default` | `PositiveOnlySwitch` | Switch | 「仅显示阳性」；默认关；只影响显示，不改数据 |
| `Stc/ExpandAll/Default` | `ExpandAllButton` | Button（text） | 展开 / 收起全部 |
| `Stc/TreeNode/Default` | `StcTreeNode` | Tree（自定义节点） | 分组/病灶/属性；状态、置信度、待核对、空值；与 ROI 双向联动 |
| `Stc/Legend/Default` | `StcLegend` | 自定义 | 状态图例 +「空值 ≠ 不存在」；固定显示 |
| `Stc/AttributeValue/Default` | `StcAttributeValue` | 自定义 | 属性值（下叶/不清/10–20 mm 等）；读取状态控制可选值 |

### 3.4 报告 FRG（M2 / M3 / M4）

| Figma 规范名 | 建议代码组件 | AntD 基础 | 说明 |
|---|---|---|---|
| `Report/Panel/Default` | `ReportPanel` | Card | 报告容器 |
| `Report/AiBadge/Default` | `AiBadge` | Tag（自定义） | 常驻、不可关闭；报告区放大加粗展示，STC 标题旁同步小号同文标识 |
| `Report/ConsistencyBanner/Default` | `ConsistencyBanner` | Alert + Button | 报告与树不一致时提示并支持定位；文案/颜色来自 warning 令牌 |
| `Report/Body/Default` | `ReportBody` | 自定义 | FINDINGS / IMPRESSION；只读/编辑两态；英文正文 |
| `Report/ReviewNote/Default` | `ReviewNote` | Input.TextArea | 0/200 字；超限禁用；草稿可编辑，锁定后只读；不参与 AI 生成 |
| `Report/OperationLog/Default` | `OperationLog` | Timeline / List | 只读、倒序、不可删除；用于审计追溯 |
| `Report/MoreMenu/Default` | `ReportMoreMenu` | Dropdown | 复制报告、查看历史版本、全部记录等次级操作 |
| `Report/ExportButton/Default` | `ExportButton` | Button | 草稿禁用并说明原因；确认后可导出；导出前校验锁定与必填 |

### 3.5 页面级业务组件

| Figma 规范名 | 建议代码组件 | AntD 基础 | 所在页面 |
|---|---|---|---|
| `Cases/FilterBar/Default` | `CaseFilterBar` | Input + Segmented + Select | M5/病例库 |
| `Cases/Table/Default` | `CaseTable` | Table | M5/病例库；列含状态、进度、操作；行操作按状态禁用 |
| `Cases/StatsCards/Default` | `CaseStatsCards` | Card + Statistic | M5/病例库 |
| `Study/Stepper/Default` | `StudyStepper` | Steps | M1/新建检查 |
| `Study/Uploader/Default` | `StudyUploader` | Upload.Dragger | M1/新建检查；支持 DICOM/JPG/PNG；本地处理 |
| `Study/FileList/Default` | `StudyFileList` | Upload（fileList） | M1/新建检查；显示文件大小/类型/质控状态 |
| `Study/InfoForm/Default` | `StudyInfoForm` | Form + Input + Select | M1/新建检查；只保存脱敏号 |
| `CaseDetail/Header/Default` | `CaseDetailHeader` | Card + Descriptions | M5/病例详情 |
| `CaseDetail/HistoryList/Default` | `StudyHistoryList` | List / Timeline | M5/病例详情；历次检查；已确认只读 |
| `Report/Editor/Default` | `ReportEditor` | 自定义 + Input | M4/报告编辑；按 Findings 段落编辑，保留影像/节点参照 |
| `Template/List/Default` | `TemplateList` | List / Menu | M7/报告模板库 |
| `Template/Editor/Default` | `TemplateEditor` | Form + Input + Tabs | M7/报告模板库 |
| `Template/Preview/Default` | `TemplatePreview` | 自定义 | M7/报告模板库；A4 版式预览 |
| `Audit/FilterBar/Default` | `AuditFilterBar` | Input + Checkbox + Select | M7/审核记录 |
| `Audit/Table/Default` | `AuditTable` | Table | M7/审核记录；只读、支持导出 |
| `Settings/Section/Default` | `SettingsSection` | Card + Form | M7/系统设置；只读/可编辑按权限 |

## 4. 状态与变体命名

| 状态 | 规范标签（示例） | 视觉要求 |
|---|---|---|
| 存在 / 通过 / 已确认 | `Status/Present` / `Status/Success` | success 符号 + 文案 + 圆点（颜色非唯一信息） |
| 不存在 | `Status/Absent` | 中性色 + 文案；**不得与「空值」混用** |
| 待核对 | `Status/Check` | warning 颜色 + 文案 + 警告图标 |
| 空值（未评估） | `Status/Empty` | 中性底 +「空值/未评估」；`空值 ≠ 不存在` |
| 失败 | `Status/Failed` | error 颜色 +「分析失败」+ 重试入口 |
| 锁定 | `Status/Locked` | lock 图标 +「已锁定」；已确认后禁止编辑 |
| 分析中 / 加载中 | `Status/Running` | 状态 chip + 进度条/加载环；禁止重复触发 |
| AI 输出 | `AiBadge` | 常驻「AI 辅助 · 需医生审核」，不可关闭 |

- 组件变体示例：`Button/Primary/Default`、`Button/Primary/Disabled`、`Tree/Node/Present`、`Tree/Node/Absent`、`Tree/Node/Uncertain`、`Tree/Node/Empty`。
- 颜色语义与状态文字：见 [design-tokens.md](./design-tokens.md) 的 status 令牌。

## 5. 实现注意事项

- **圆环加载**：`LoaderRing` 用显式 SVG `path` 圆弧（`stroke-linecap="round"`）从 12 点顺时针；不使用 `stroke-dasharray` 画圆弧——Figma 导入对圆形虚线参数会把弧拆成多段（2026-12-18 已修复）。
- **进度不重复**：影像加载只用 `LoaderRing`；STC 只用 `ProgressBar` + 状态 chip；同一区域不得叠加第二套进度/加载指示。
- **AI 标识**：`AiBadge` 在两个位置常驻（报告区 + STC 标题旁）；导出 PDF 同样保留。
- **锁定状态**：已确认病例从 M5/病例库进入 M6/报告预览与导出只读；不回到工作台编辑。
- **无障碍**：键盘可达、焦点可见（focus-visible）、状态色之外必须有文字/图标、图标按钮带 aria-label。
- **不实现的内容**：真实模型推理、DICOM 解析、数据库、导出算法等由后端/前端各自模块负责；本表只定义 UI 组件映射。

## 6. 待前端确认

- 代码组件名称与目录（仓库前端目录尚未建立，CODEOWNERS 已注明）。
- 是否用 AntD `Progress` 替换 `LoaderRing`（需保持细环与实心弧的视觉）。
- 树节点是否采用 AntD `Tree` 自定义 `titleRender`，还是完全自绘。
- 弹窗/Toast/菜单的焦点管理与键盘交互细节。
- 报告编辑器的富文本方案与只读渲染方案。

## 7. 变更记录

| 版本 | 日期 | 变更 | 作者 |
|---|---|---|---|
| 1.0.0 | 2026-12-20 | 首版：整理 UI v1.0 基础控件与业务组件映射；记录加载环 path 修复与进度去重规则 | UI 设计师 |
