# 资产清单说明（manifests）

| 项目 | 内容 |
|---|---|
| 文档编号 | AGS-PXDR-MANIFEST-001 |
| 版本 | 0.2.0 |
| 状态 | 试用（W2） |
| 更新日期 | 2026-12-19 |
| 适用范围 | 模型、adapter、结构化模板、提示词的资产元数据管理 |
| 维护 | 后端 / AI 集成 |
| 依据 | `docs/development-standards.md` 8.5、9.4、9.5、11.4；ADR-0003、ADR-0004、ADR-0005；《项目计划书 V1.0》1.4、6.2 |
| 关联文档 | [`models.yaml`](./models.yaml)、[`templates.yaml`](./templates.yaml)、[`prompts.yaml`](./prompts.yaml) |

## 摘要

本目录按开发规范 8.5 管理演示版依赖的模型与资产元数据，不含权重、模型二进制、PHI 或密钥。三个 YAML 分别记录底座模型与 adapter、结构化模板、提示词；未知字段统一为 `null`，通过 `status` 区分待确认/缺失/已到位。资产实际变更须走数据变更记录与评审，本目录只做元数据登记。

## 目录

1. 目的与范围
2. 文件结构
3. 字段与规范条款映射
4. 状态与枚举
5. 版本与变更规则
6. 维护规则
7. 参考

## 1. 目的与范围

- 满足开发规范 8.5、9.4、9.5 和 ADR-0003/0004/0005 对资产清单的要求：记录名称、版本、来源、许可证、SHA-256、大小、放置路径及模板/提示词绑定关系。
- 为 W2 资料清单、G1（2026-12-31）模型可行性评审和 W4（2027-01-03）模板最终确认提供单一事实来源。
- **不纳入**：权重/adapter 二进制、真实患者影像、PHI、密钥、token；大文件存放于团队受控存储或目标机本地目录，通过 `storage.path` 引用。

## 2. 文件结构

| 文件 | 内容 | Owner |
|---|---|---|
| [`models.yaml`](./models.yaml) | 底座模型 `HuatuoGPT-Vision-7B-Qwen2.5VL`（BF16）与 TGST LoRA adapter（rank 8、alpha 16、`q_proj`/`v_proj`），以及推理加载/量化配置 | AI 集成 / 后端 |
| [`templates.yaml`](./templates.yaml) | `template.json` 版本、结构（94 字段，左右各 47）、选项/`other` 对齐、VQA 覆盖与校验状态 | AI 集成 / 临床顾问 |
| [`prompts.yaml`](./prompts.yaml) | FRG、VQA、STC 提示词现状（内嵌脚本）、来源脚本校验、抽取后校验及模板绑定 | AI 集成 |

## 3. 字段与规范条款映射

| 规范要求 | 条款 | YAML 字段 |
|---|---|---|
| 名称 | 8.5 | `name` |
| 版本 | 8.5、9.4 | `version`（模板使用 `MAJOR.MINOR.PATCH`；提示词与模板分别版本化） |
| 来源 | 8.5 | `source`（`kind`、`url`/`file`、`revision`、`provided_by`） |
| 许可证 | 8.5、9.5 | `license.name`、`license.url`、`license.mit_compatible` |
| SHA-256 | 8.5、9.5 | `checksum.algorithm`、`checksum.value`；提示词另以 `source.checksum` 校验来源脚本 |
| 大小 | 8.5、9.5 | `size_bytes` |
| 放置路径 | 8.5 | `storage.path`、`storage.format`（不存放大文件） |
| Adapter 参数 | 9.5 | `training_version`、`training_date`、`lora.rank`、`lora.alpha`、`lora.target_modules` |
| 量化方式/推理框架 | 9.5 | `inference.primary_backend`、`inference.fallback_backend`、`inference.quantization.*` |
| 模板结构与校验 | 9.4 | `structure`、`options`、`vqa_coverage`、`validation`、`versioning_scheme` |
| 提示词绑定 | 9.4 | `bound_template_id`、`bound_template_version`、`reuses` |
| 风险追溯 | 开发规范 5.4 / 项目计划书 8.7 | `related_risks`（编号对应 W2 风险登记，如 `PRJ-R-03`） |

## 4. 状态与枚举

资产 `status` 取值（与 W2 资料清单状态一致）：

| 值 | 含义 |
|---|---|
| `available` | 已到位并完成来源、版本、license、SHA-256 校验 |
| `pending_author` | 已知需由作者/第三方提供，当前未到位 |
| `pending_confirm` | 已有来源线索或包内文件，关键字段未确认 |
| `missing` | 当前没有可用文件或信息 |
| `blocked` | 已发现阻止使用的问题，需记录原因及处理人 |

其他枚举约定：

- `license.mit_compatible`：`true` / `false` / 评估结论说明；未评估时为 `null`。
- `options.other_alignment`：`unaligned` / `aligned`；对齐前 `options.other_enabled` 必须为 `false`（ADR-0004）。
- `validation.*`：`true` / `false` / `null`（未验证）。
- 未核实的值统一为 `null`；不得以猜测值或占位文本代替。

## 5. 版本与变更规则

- `schema_version` 遵循 SemVer；清单结构变更时升版本。
- 资产版本独立于应用版本（开发规范 4.6）：底座、adapter、模板、提示词分别版本化；模板使用 `MAJOR.MINOR.PATCH`，提示词与模板版本绑定。
- 资产实际变更（模板/选项/提示词、模型/adapter、量化方式、推理框架版本）必须按 `docs/templates/change-record.md` 记录，并按开发规范 5.3 评审；`other` 对齐还需临床顾问、AI 集成与测试评审（9.4）。
- 仅更新本目录的登记信息/状态时，通过 PR 更新并说明证据；`status`/`confirmed_at` 更新须附确认证据。

## 6. 维护规则

- Owner：后端 / AI 集成；模板相关结论由临床顾问确认；许可证结论由技术负责人评估。
- 每次确认或资产变更后同步更新：对应 YAML、`updated_at`、`status`、`confirmed_at`，并检查与 W2 资料清单/风险登记一致。
- 不得提交权重、真实患者影像、PHI、密钥或未审查的第三方权重；模型加载遵循 SEC-MODEL-01（本地受控目录、`safetensors`、SHA-256、`trust_remote_code=False`）。

## 7. 参考

- [团队开发规范](../docs/development-standards.md) 8.5、9.4、9.5、11.4
- [ADR-0003 本地推理栈](../docs/adr/0003-local-inference-stack.md)
- [ADR-0004 模板与提示词版本化](../docs/adr/0004-template-and-prompt-versioning.md)
- [ADR-0005 数据持久化与迁移](../docs/adr/0005-data-persistence-and-migrations.md)
- [安全基线](../docs/security.md) 3.7 SEC-MODEL、3.8 SEC-SUP
- W2 资料清单与风险登记（PR2，合并后生效；本 PR 不建立链接以避免死链）
