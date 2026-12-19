# API 错误结构

| 项目 | 内容 |
|---|---|
| 文档编号 | AGS-PXDR-API-004 |
| 版本 | 0.1.0 |
| 状态 | 草案（结构） |
| 更新日期 | 2026-12-19 |
| 适用范围 | 应用服务本地 HTTP API 的统一错误响应与错误码 |
| 维护 / Owner | 后端 |
| 依据 | `docs/development-standards.md` 2.3、10.4、11.4；`docs/security.md` 3.6 SEC-API-05；计划书 4.2、4.3、5.3 |
| 关联文档 | [API 总览](./README.md)、[通用约定](./conventions.md)、[鉴权](./auth.md)、[示例](./examples.md) |

## 摘要

本文档约定 API 统一错误响应结构与错误码表。错误响应不泄露堆栈、SQL、内部路径或 PHI；`message` 面向界面中文提示，`correlation_id` 用于日志关联。具体错误码集合以 W5 实现与 OpenAPI 为准。

## 目录

1. 统一错误结构
2. 字段说明
3. HTTP 状态码与错误码（草案）
4. 错误处理规则
5. 待确认事项
6. 变更记录
7. 参考

## 1. 统一错误结构

```json
{
  "code": "VALIDATION_ERROR",
  "message": "请求参数不合法：缺少必填字段",
  "details": {
    "field": "example_field"
  },
  "correlation_id": "req-00000000"
}
```

## 2. 字段说明

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `code` | string | 是 | 稳定错误码，供前端分支处理 |
| `message` | string | 是 | 面向界面的中文错误提示，可操作但不含敏感信息 |
| `details` | object/array | 否 | 字段级校验信息等结构化详情；不得含堆栈/内部路径 |
| `correlation_id` | string | 是 | 请求/日志关联 ID，便于排障 |

## 3. HTTP 状态码与错误码（草案）

| HTTP | `code` | 场景 | 状态 |
|---|---|---|---|
| 400/422 | `BAD_REQUEST` / `VALIDATION_ERROR` | 请求格式/参数错误、Pydantic 校验失败 | 待确认 |
| 401 | `UNAUTHORIZED` | 缺少或无效令牌 | 已确定（SEC-API-05） |
| 403 | `FORBIDDEN` | 无权限操作 | 已确定（SEC-API-05） |
| 404 | `NOT_FOUND` | 病例/任务/节点不存在 | 待确认 |
| 409 | `CONFLICT` | 状态冲突（锁定病例、版本过期等） | 待确认 |
| 413/429 | `PAYLOAD_TOO_LARGE` / `RATE_LIMITED` | 请求/上传超限、请求过于频繁（SEC-API-04） | 待确认 |
| 415 | `UNSUPPORTED_MEDIA_TYPE` | 不支持的影像/文件格式 | 待确认 |
| 500 | `INTERNAL_ERROR` | 服务内部错误（通用信息 + `correlation_id`） | 已确定原则 |
| 503 | `MODEL_UNAVAILABLE` | 模型服务不可用/加载失败/显存不足 | 待确认 |
| 504 | `INFERENCE_TIMEOUT` | 推理超时（可重试一次，见计划书 M2） | 待确认 |

> 错误码以 FastAPI 异常处理与 OpenAPI 最终定义为准；新增/修改错误码需同步更新本文档与测试。

## 4. 错误处理规则

- 统一异常处理，不向客户端泄露堆栈、SQL、内部路径或配置细节（开发规范 2.3）。
- 错误响应不包含 PHI、令牌或完整报告原文；日志关联 `correlation_id`。
- 模型不可用、显存不足、超时等需给出明确提示；FRG/STC 允许单边降级（计划书 4.2、5.3）。
- 前端按 `code` 做分支处理，`message` 仅作展示文本。

## 5. 待确认事项

| 编号 | 事项 | 责任方 | 目标时间 |
|---|---|---|---|
| E-01 | 完整错误码集合与状态码映射 | 后端 | W5 |
| E-02 | `details` 结构与字段级错误格式 | 后端 / 前端 | W5 |
| E-03 | 显存不足、超时、降级的具体错误码 | 后端 / AI 集成 | W5 |
| E-04 | `correlation_id` 生成规则与日志关联 | 后端 | W3/W5 |

## 6. 变更记录

| 版本 | 日期 | 修改人 | 说明 |
|---|---|---|---|
| 0.1.0 | 2026-12-19 | 后端 | 建立 API 错误结构文档骨架 |

## 7. 参考

- [API 总览](./README.md)、[通用约定](./conventions.md)、[鉴权](./auth.md)、[示例](./examples.md)
- [团队开发规范](../development-standards.md) 2.3、10.4
- [安全基线](../security.md) 3.6 SEC-API
- 《AGS_PXDR 项目计划书 V1.0》4.2、4.3、5.3
