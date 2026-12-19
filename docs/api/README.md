# API 文档

| 项目 | 内容 |
|---|---|
| 文档编号 | AGS-PXDR-API-001 |
| 版本 | 0.1.0 |
| 状态 | 草案（结构） |
| 更新日期 | 2026-12-19 |
| 适用范围 | 前端（Electron/React）↔ 应用服务（FastAPI）的本地 HTTP API 文档体系 |
| 维护 / Owner | 后端 |
| 依据 | `docs/development-standards.md` 2.3、11.2、11.4、11.5；ADR-0002；`docs/security.md` 3.6 |
| 关联文档 | [通用约定](./conventions.md)、[鉴权](./auth.md)、[错误码](./errors.md)、[示例](./examples.md) |

## 摘要

本目录是 API 文档体系的入口，按开发规范 11.2 组织 OpenAPI、鉴权、错误码与示例四类内容。当前阶段仅建立文档结构与约定骨架；**正式契约由 W5 起 FastAPI 路由与 Pydantic 模型自动生成 OpenAPI**，本目录不手写重复的 OpenAPI 规格。未确认事项统一标记为“待补充（W3/W5）”，不得把草稿当作最终接口。

## 目录

1. 目的与范围
2. 当前状态与演进
3. 文档结构导航
4. 契约管理、编写与维护规则
5. 变更记录
6. 参考

## 1. 目的与范围

- 读者：前端开发、后端开发、测试与评审人。
- 对象：本机应用服务 `http://127.0.0.1:<port>` 提供的业务 API，覆盖 M1–M7 模块。
- 不包含：模型服务内部接口（vLLM/推理进程调用方式）；数据库 schema 细节；部署操作步骤（见 `docs/runbook.md`）。
- 所有文档、示例与链接不得包含 PHI、密钥、令牌、真实患者影像或真实报告数据。

## 2. 当前状态与演进

| 阶段 | 产出 | 说明 |
|---|---|---|
| W2（当前） | `docs/api/` 文档结构骨架 | 只定义目录、元信息、通用约定占位与维护流程 |
| W3 | 端口、认证下发方式、启动流程确认 | 回填到 [通用约定](./conventions.md) 与 [鉴权](./auth.md) |
| W5 起 | FastAPI 路由 + Pydantic 模型自动生成 OpenAPI | OpenAPI 为唯一接口契约；前端生成/校验 TypeScript 类型 |
| W8（G2） | FRG 端到端相关接口联调 | 接口示例与错误码随实现同步补齐 |

- OpenAPI 生成位置与导出文件名：待补充（W5 实现时确定，列入本目录）。
- 本阶段禁止手写正式 `openapi.yaml` / `openapi.json`（开发规范 2.3、11.5）。

## 3. 文档结构导航

| 文档 | 内容 | 状态 |
|---|---|---|
| [conventions.md](./conventions.md) | 地址/版本、字段命名、时间、分页、幂等、超时约定 | 结构草案 |
| [auth.md](./auth.md) | 本机认证、令牌/会话、回环绑定、CORS/Origin/Host 校验 | 结构草案 |
| [errors.md](./errors.md) | 统一错误结构、HTTP 状态码、错误码表 | 结构草案 |
| [examples.md](./examples.md) | 合成请求/响应示例（无 PHI） | 结构草案 |
| OpenAPI（待生成） | W5 起由 FastAPI 自动生成，本表届时补充链接 | 未开始 |

## 4. 契约管理、编写与维护规则

- **唯一契约**：OpenAPI 作为前后端接口契约（ADR-0002）；前端类型生成或校验，破坏性变更显式版本化并评审。
- **文档随代码**：接口实现、鉴权、错误码或示例变化时，在同一 PR 更新对应文档（开发规范 11.3）。
- **变更记录**：API 数据契约变更按 [`change-record.md`](../templates/change-record.md) 记录（类型选 API）。
- **评审**：`/docs/api/` 的 CODEOWNERS 为 `@MrLynn-123 @Eason-Chan4`；作者不能自批，需非作者批准；接口字段需前端评审确认。
- **写作**：中文文档，API 字段/枚举/HTTP 方法与路径用英文，时间 UTC ISO 8601；SemVer、`YYYY-MM-DD`、相对链接、代码块标注语言；未确认项标 `待补充（W3/W5）`。
- **脱敏**：示例必须为合成/占位数据，不得出现真实影像、患者信息、令牌或密钥。

## 5. 变更记录

| 版本 | 日期 | 修改人 | 说明 |
|---|---|---|---|
| 0.1.0 | 2026-12-19 | 后端 | 建立 API 文档目录与结构骨架（conventions/auth/errors/examples） |

## 6. 参考

- [团队开发规范](../development-standards.md) 2.3、11.2–11.5；[ADR-0002 应用技术栈](../adr/0002-application-tech-stack.md)
- [安全基线](../security.md) 3.6 SEC-API；[数据变更记录模板](../templates/change-record.md)
- 《AGS_PXDR 项目计划书 V1.0》3.1、3.2、4.3–4.7、5.1–5.3
