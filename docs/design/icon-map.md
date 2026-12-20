# 图标映射

| 项目 | 内容 |
|---|---|
| 文档编号 | AGS-PXDR-DESIGN-004 |
| 版本 | 1.0.0 |
| 状态 | 首版（随 UI v1.0） |
| 更新日期 | 2026-12-20 |
| 适用范围 | Figma 设计稿图标 → 代码 `AppIcon` / Ant Design Icons 映射 |
| 维护 / Owner | UI 设计师（@crownmoch） |
| 依据 | `docs/development-standards.md` §3.3、§3.5、§3.6、§11.2；ADR-0006；UI v1.0 的 `设计系统/组件与令牌` 页 |
| 关联文档 | [设计系统入口](./README.md)、[设计令牌](./design-tokens.md)、[组件映射](./component-map.md) |

## 摘要

首版图标采用 24×24 线性图标规范：`viewBox=0 0 24 24`，描边 1.6–1.8，圆头/圆角连接，随文字颜色继承（`currentColor`）；当前共 37 个名称。Figma 规范名为 `Icon/<名称>/Default`，代码通过 `<AppIcon name="..." />` 使用；如 Ant Design 有视觉一致的同义图标，优先使用 AntD（符合 ADR-0002 的复用原则）。

**当前状态**：图标在 UI v1.0 中以自定义 SVG 形式随设计稿/代码落地；Figma 组件集与独立图标库尚未建立（`02 Components` 页面待建）。

## 使用规则

- 图标不单独承载必须信息：必须有文字或可访问名称（`aria-label` / `title`）。
- 尺寸：默认 16–18px；顶栏/工具按钮 20–24px；24px 网格。不得拉伸或改变描边比例。
- 颜色：默认 `color/text/secondary`；激活/强调用 `color/brand/primary`；告警/错误用 `color/status/warning` / `color/status/error`。状态色必须配文字。
- 语义映射：新图标先查本表；缺失由 UI 设计师添加，不得用形状相近的图标代替。
- 图标名使用 kebab-case；组件名 `Icon/<kebab-name>/Default`。
- 无真实患者信息、无第三方商标；图标许可证随仓库（MIT/项目资产）记录。

## 图标清单

| 图标名 | 语义 / 用途 | 主要出现位置 | Ant Design 可替代（可选） |
|---|---|---|---|
| `scan` | 品牌扫描/影像识别标识 | 顶栏 Logo | ScanOutlined（需视觉确认） |
| `upload` | 导入影像、上传文件 | 操作栏、空态 | UploadOutlined |
| `play` | 开始/重新推理、运行 | 操作栏、播放态 | PlayCircleOutlined |
| `save` | 保存草稿 | 操作栏 | SaveOutlined |
| `send` | 提交审阅 | 操作栏 | SendOutlined |
| `edit` | 编辑报告/编辑模式 | 报告操作、按钮 | EditOutlined |
| `copy` | 复制报告/复制病例号 | 更多菜单、报告 | CopyOutlined |
| `globe` | 语言、翻译、外部链接 | 翻译、语言设置 | GlobalOutlined |
| `lock` | 锁定、已确认、本地数据保护 | 状态 chip、底部状态栏 | LockOutlined |
| `warn` | 警告、需核对、错误提示 | 一致性/警告条、质量提示 | WarningOutlined |
| `info` | 信息、说明、模型版本提示 | DICOM 预处理说明、FRG 模型信息 | InfoCircleOutlined |
| `check` | 成功、通过、完成 | 质量检查、完成状态 | CheckOutlined |
| `search` | 搜索病例/节点/模板 | 搜索框、筛选 | SearchOutlined |
| `plus` | 新增、放大、新建 | 新建检查、新建模板、缩放 | PlusOutlined |
| `minus` | 减少、缩小 | 缩放控制 | MinusOutlined |
| `fit` | 适配窗口/全屏 | 影像工具 | FullscreenOutlined |
| `reset` | 重置视图/恢复默认 | 影像、筛选 | ReloadOutlined |
| `bell` | 通知 | 顶栏 | BellOutlined |
| `help` | 帮助、快捷键、文档 | 顶栏 | QuestionCircleOutlined |
| `sparkle` | AI 生成、AI 标识点缀 | 报告 AI 标识、模板 AI 内容 | 无直接对应（自定义） |
| `clock` | 时间、进行中 | 审核记录、报告状态 | ClockCircleOutlined |
| `flag` | 标记/标记异常或重要项 | 状态与筛选（按需） | FlagOutlined |
| `download` | 导出/下载 PDF | 操作栏、导出设置 | DownloadOutlined |
| `filter` | 筛选 | 顶栏/列表筛选 | FilterOutlined |
| `star` | 收藏/默认模板（按需） | 模板、病例（按需） | StarOutlined |
| `image` | 影像/图片 | 空态、影像面板 | PictureOutlined |
| `user` | 用户/医生/患者占位 | 头像占位、顶栏 | UserOutlined |
| `folder` | 文件夹、存储路径 | 系统设置、数据与隐私 | FolderOpenOutlined |
| `file` | 文件、报告/模板卡片 | 报告空态、模板 | FileOutlined |
| `gear` | 设置 | 系统设置 | SettingOutlined |
| `cpu` | 推理设备、GPU、模型配置 | 系统设置、模型状态 | 自定义（可用 ControlOutlined 替代需确认） |
| `database` | 本地数据库、存储 | 系统设置、状态 | DatabaseOutlined |
| `monitor` | 界面与显示、桌面端 | 系统设置 | DesktopOutlined |
| `arrow-left` | 返回 | 新建检查、返回病例库 | ArrowLeftOutlined |
| `template` | 报告模板 | 报告模板库、模板操作 | FileTextOutlined |
| `chevron-down` | 展开、下拉 | 树分组、下拉、展开全部 | DownOutlined |
| `chevron-right` | 折叠/进入 | 树分组、列表项 | RightOutlined |

## 当前设计稿中的图标示例（`设计系统/组件与令牌` 页）

卡片 09 展示 13 个代表图标：`scan`、`upload`、`play`、`save`、`send`、`edit`、`copy`、`globe`、`lock`、`warn`、`info`、`check`。其余图标在上述页面中按实际语义使用。

## 变更记录

| 版本 | 日期 | 变更 | 作者 |
|---|---|---|---|
| 1.0.0 | 2026-12-20 | 首版：整理 37 个图标名称、语义、出现位置与 AntD 可选替代 | UI 设计师 |
