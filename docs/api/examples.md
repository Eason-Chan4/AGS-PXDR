# API 示例

| 项目 | 内容 |
|---|---|
| 文档编号 | AGS-PXDR-API-005 |
| 版本 | 0.1.0 |
| 状态 | 草案（结构） |
| 更新日期 | 2026-12-19 |
| 适用范围 | 应用服务本地 HTTP API 的请求/响应示例 |
| 维护 / Owner | 后端 |
| 依据 | `docs/development-standards.md` 11.2、11.4；`docs/security.md` 10.2；计划书 5.1–5.3 |
| 关联文档 | [API 总览](./README.md)、[通用约定](./conventions.md)、[鉴权](./auth.md)、[错误码](./errors.md) |

## 摘要

本文档用于存放 API 请求/响应示例。示例必须使用合成/占位数据，不得包含 PHI、密钥、令牌、真实患者影像或真实报告。当前仅建立示例结构与清单；具体接口示例在 W5 实现后按 OpenAPI 补充。

## 目录

1. 使用规则
2. 通用请求头示例
3. 错误响应示例
4. 示例清单（待补充）
5. 变更记录
6. 参考

## 1. 使用规则

- 所有示例中的 ID、日期、文本、版本均为合成占位数据，不得与最终 OpenAPI 冲突（以 W5 生成结果为准）。
- 示例中的请求头不包含真实令牌（使用 `<local_token>` 占位）；医疗影像/报告示例只能使用脱敏或合成数据。

## 2. 通用请求头示例

```http
GET /api/v1/health HTTP/1.1
Host: 127.0.0.1:<port>
Accept: application/json
Authorization: Bearer <local_token>
```

## 3. 错误响应示例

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

## 4. 示例清单（待补充）

| 模块 | 示例 | 状态 |
|---|---|---|
| 系统 | 健康检查成功/失败 | 待补充（W5） |
| M1 影像 | 导入/预处理结果与质量警告 | 待补充（W5） |
| M2 推理 | 启动任务、进度事件、FRG/STC 结果 | 待补充（W5） |
| M3/M4 | 病例工作区/树/报告读取、保存/确认/版本冲突 | 待补充（W5） |
| M5/M6 | 病例检索/历史版本、PDF 导出下载 | 待补充（W5） |

## 5. 变更记录

| 版本 | 日期 | 修改人 | 说明 |
|---|---|---|---|
| 0.1.0 | 2026-12-19 | 后端 | 建立 API 示例文档骨架与示例清单 |

## 6. 参考

- [API 总览](./README.md)、[通用约定](./conventions.md)、[鉴权](./auth.md)、[错误码](./errors.md)
- [团队开发规范](../development-standards.md) 11.2、11.4
- [安全基线](../security.md) 10.2 隐私与 PHI
- 《AGS_PXDR 项目计划书 V1.0》5.1–5.3
