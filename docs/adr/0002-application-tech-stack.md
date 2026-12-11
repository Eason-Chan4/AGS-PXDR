# ADR-0002: 应用技术栈：React/TypeScript/Electron + Python/FastAPI

- **状态**：已接受（Accepted）
- **日期**：2026-12-11
- **决策人**：技术负责人
- **评审人**：项目经理、UI 设计师、前端、后端、AI 集成、测试
- **关联**：项目计划书 3.1、4.3、4.5、4.7；开发规范 2.2、2.3
- **取代**：无
- **被取代**：无

## 背景

软件需要提供双栏界面（左侧影像、右侧结构化树与报告）、树/报告编辑、病例检索、PDF 预览与设置界面。前端需要处理影像查看、树形编辑、富文本与复杂状态；后端需要与 Python 模型推理、SQLite 病例库、文件存储和审计集成。

项目计划书列出 React + TypeScript + Ant Design（备选 Vue 3 + Element Plus），交付期使用 Electron 封装；后端运行在 WSL2 的 Python 环境。团队规模小，需要一套团队能维护、能快速演示、能逐步生产化的技术栈。

## 决策

采用以下应用技术栈：

### 前端

- **React 18 + TypeScript + Vite**：类型化组件与快速构建。
- **Ant Design 5**：表单、表格、树、弹窗等企业级组件，减少自研成本。
- **Electron**：交付期桌面封装；开发期可用本地 Web 调试。
- **Node.js 22 LTS + pnpm**：版本由 `.nvmrc`/`packageManager` 锁定。
- **状态与服务端数据**：局部状态优先；服务端状态使用 TanStack Query（如采用）；全局状态选型另记 ADR。

### 后端

- **Python 3.12**：与 AI 推理、DICOM 处理、PDF 生成共用语言。
- **FastAPI + Pydantic v2**：本地 HTTP API、OpenAPI 契约、请求/响应校验。
- **SQLAlchemy 2.x + Alembic**：ORM 与数据库迁移。
- **SQLite（演示版）**：单用户本地病例库；多用户/网络版再迁移 PostgreSQL（见 ADR-0005）。
- **Uvicorn**：本地应用服务；模型服务独立进程/端口。

### 契约与安全

- OpenAPI 作为前后端接口契约；前端类型生成或校验，破坏性变更显式版本化。
- Electron 开启 `contextIsolation`、`sandbox`，关闭 `nodeIntegration`；preload 仅暴露白名单 API。
- 本地服务仅绑定 `127.0.0.1`，使用令牌/会话认证。

## 后果

### 正面

- 前后端均为团队熟悉/计划书列出的技术，学习成本低。
- TypeScript + Pydantic 提供两端类型安全，减少接口漂移。
- Python 后端与 AI/模型/DICOM/PDF 生态一致，避免多语言胶水。
- Ant Design 提供成熟组件，适合快速搭建演示版。
- Electron 可直接复用 Web UI，交付期封装成本可控。

### 负面与取舍

- 两套运行时（Node + Python）与两套依赖管理，CI/环境复杂度增加。
- Electron 带来包体积、内存与安全加固成本。
- SQLite 并发写入能力有限，不适合多用户/高并发；后续迁移有成本。
- Ant Design 默认视觉风格较强，需要设计令牌与主题定制避免“千篇一律”。
- React/Vue 的选择对团队长期维护有影响；若团队后续明确转向 Vue，需要通过新 ADR 变更。

### 后续行动

- [ ] 建立 OpenAPI 生成/校验流程，纳入 CI。
- [ ] 完成 Electron 安全基线配置与 IPC 白名单。
- [ ] 在 G2 前验证双栏界面、影像查看、树/报告编辑的性能。
- [ ] 在 ADR-0005 中明确 SQLite → PostgreSQL 的迁移触发条件。
- [ ] 设计令牌与 Ant Design 主题在 ADR-0006 中落地。

## 备选方案

| 方案 | 优点 | 缺点 | 为什么未选 |
|---|---|---|---|
| Vue 3 + Element Plus | 计划书备选；模板语法直观 | 团队当前基线为 React；计划书首选 React | 保持团队一致，避免双栈 |
| PyQt/PySide 桌面 | 单一 Python 栈、原生桌面 | 复杂界面/富文本/树编辑开发慢，Web 生态弱 | 交付效率低 |
| Tauri | 包体积小、内存低 | Rust 工具链与团队技能不匹配 | 当前阶段收益不足 |
| 纯 Web（浏览器访问） | 部署简单 | 无桌面封装、文件/打印/本地模型集成弱 | 不符合交付形态 |
| React + Electron + FastAPI（本方案） | 兼顾开发效率、桌面交付与 Python 生态 | 双运行时、Electron 安全成本 | 当前约束下最平衡 |

## 参考

- 《AGS_PXDR 项目计划书 V1.0》3.1 逻辑架构、4.3 M3、4.5 M5、4.7 M7
- `docs/development-standards.md` 2.2 前端、2.3 后端
- [ADR-0001](./0001-local-first-desktop-architecture.md)
- [ADR-0005](./0005-data-persistence-and-migrations.md)
- [ADR-0006](./0006-ui-design-system-and-figma-workflow.md)
