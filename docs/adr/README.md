# 架构决策记录（ADR）

本目录记录 AGS_PXDR 的架构与关键技术决策。ADR 说明“为什么这样选”，而不是重复项目计划书的需求或开发规范的具体规则。

## 为什么使用 ADR

- 项目周期 18 个月，团队规模小、角色重叠，口头决策容易丢失或被误传。
- 模型、模板、提示词、数据、设计系统等决策会跨模块影响，必须留下背景、取舍与后果。
- 新成员（以及 AI 辅助开发会话）需要快速理解决策边界，避免重复讨论或无意推翻。
- Gate 评审、验收与问题追溯需要可引用的决策记录。

## 状态

| 状态 | 含义 |
|---|---|
| 提议（Proposed） | 已提出，尚未最终确认；可以讨论和修改 |
| 已接受（Accepted） | 当前生效的决策；实现与评审以此为准 |
| 已取代（Superseded） | 被新的 ADR 取代；保留原文，注明取代者 |
| 已废弃（Deprecated） | 不再适用，但暂未被新 ADR 取代 |

## 编号与命名

- 文件名：`NNNN-kebab-case-title.md`，如 `0001-local-first-desktop-architecture.md`。
- 编号从 `0000` 开始，四位数字，按时间递增；不得复用或跳号后回填。
- 标题使用中文或英文均可，但同一 ADR 内保持一致。
- 索引中的编号、标题、状态、日期必须与文件正文一致。

## 如何新增 ADR

1. 复制 [`template.md`](./template.md) 为 `NNNN-<topic>.md`，编号取现有最大编号 + 1。
2. 写清楚背景、决策、后果、备选方案与参考；不要只写结论。
3. 在 PR 中评审；涉及安全、数据、模型/模板、设计系统的 ADR 须对应 owner 参与。
4. 更新本文件底部的索引表。
5. 合并后，ADR 即成为团队决策基线；实现变更时先检查是否与现有 ADR 冲突。

## 维护规则

- **已接受的 ADR 不直接改写**。需要变更时，新增一个 ADR 取代它，并在新旧双方注明。
- ADR 记录“决策”，不记录详细实现步骤；实现细节放开发规范、设计文档或代码注释。
- ADR 与项目计划书冲突时，范围/验收以计划书为准；技术选择以 ADR 为准，并回到计划书确认是否影响范围与工期。
- ADR 与开发规范冲突时，以 ADR 记录决策、以规范记录执行要求；两者不一致时由技术负责人裁决并更新对应文档。
- 每季度或 Gate 前复核一次；过期决策标为“已废弃”或由新 ADR 取代。
- ADR 不得包含 PHI（Protected Health Information，受保护的健康信息）、密钥、真实患者数据或未公开的敏感信息。

## 索引

| 编号 | 标题 | 状态 | 日期 |
|---|---|---|---|
| [ADR-0000](./0000-use-adr.md) | 使用架构决策记录（ADR） | 已接受 | 2026-12-11 |
| [ADR-0001](./0001-local-first-desktop-architecture.md) | 本地优先的 Windows + WSL2 端侧架构 | 已接受 | 2026-12-11 |
| [ADR-0002](./0002-application-tech-stack.md) | 应用技术栈：React/TypeScript/Electron + Python/FastAPI | 已接受 | 2026-12-11 |
| [ADR-0003](./0003-local-inference-stack.md) | 本地推理栈：vLLM + bitsandbytes NF4 + LoRA | 已接受 | 2026-12-11 |
| [ADR-0004](./0004-template-and-prompt-versioning.md) | 结构化模板、提示词与 FRG/STC 编排的版本化 | 已接受 | 2026-12-11 |
| [ADR-0005](./0005-data-persistence-and-migrations.md) | 数据持久化与迁移：SQLite → PostgreSQL | 已接受 | 2026-12-11 |
| [ADR-0006](./0006-ui-design-system-and-figma-workflow.md) | UI 设计系统与 Figma/figwright 协作 | 已接受 | 2026-12-11 |
| [ADR-0007](./0007-security-and-privacy-baseline.md) | 安全与隐私基线 | 已接受 | 2026-12-11 |
| [ADR-0008](./0008-git-workflow-and-ci.md) | Git 工作流与开发阶段 CI | 已接受 | 2026-12-11 |
| [ADR-0009](./0009-dicom-parsing-and-preprocessing.md) | DICOM 解析与预处理 | 已接受 | 2026-12-11 |
| [ADR-0010](./0010-report-pdf-export.md) | 报告 PDF 导出方案 | 提议 | 2026-12-11 |

## 参考

- 《AGS_PXDR 项目计划书 V1.0》（2026-12-10）
- `docs/development-standards.md`（团队开发规范 v0.1）
- [ADR 模板](./template.md)
