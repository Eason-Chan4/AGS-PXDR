# W2 资料清单（前置资产盘点）

| 项目 | 内容 |
|---|---|
| 文档编号 | AGS-PXDR-INV-001 |
| 版本 | v0.2（W2 修订稿） |
| 更新日期 | 2026-12-18 |
| 对应周次 | W2（2026-12-14 至 2026-12-20） |
| Owner | 后端 / AI 集成（待项目经理确认） |
| 依据 | 《项目计划书 V1.0》1.4、6.2、8.1、8.2 表 5；开发规范 8.5、9.4、9.5；ADR-0003、ADR-0004、ADR-0005 |

## 1. 目的与范围

本清单是 W2 交付物「资料清单」，用于盘点项目演示版启动所依赖的前置资产与资料，回答：**有什么、缺什么、版本/来源/许可证是什么、谁负责、何时到位**。

- **纳入**：结构化模板、提示词、底座模型、adapter、推理与工程依赖、测试/演示数据、相关许可与确认状态。
- **不纳入**：模型权重二进制、真实患者影像、PHI、密钥；这些不得进入仓库。
- **单一事实来源**：模型/adapter/模板/提示词的元数据以 `manifests/` 下的清单文件为准，本文件只做汇总与状态跟踪，不重复维护细节。
- **相关交付物**：风险登记见 [`risk-register.md`](./risk-register.md)。

## 2. 状态总览

资产状态与 `manifests/` 一致。下表按计划书和仓库资料盘点，尚未核验分享包原件。第 7 节的「开放」表示待办未完成。

- 已确认（`available`）：来源、版本、license、校验值等已取得并记录证据；
- 待确认（`pending_confirm`）：已有来源线索或包内文件，但关键字段未确认；
- 待提供（`pending_author`）：已知需由作者/第三方提供，当前未到位；
- 阻塞（`blocked`）：已发现阻止使用的问题，需记录原因及处理人；
- 缺失（`missing`）：当前没有可用文件或信息。

| 类别 | 名称 | 当前状态 | 关键缺口 | 关联风险 |
|---|---|---|---|---|
| 模板 | `template.json`（肺部结构化模板） | 待确认 | 最终版本、选项对齐（`other`、18 个右肺字段无 VQA 覆盖）、SHA-256 | PRJ-R-01、PRJ-R-04 |
| 提示词 | FRG / VQA / STC 提示词 | 待确认 | 无独立 prompt 文件，内嵌在 `generate_report.py` / `generate_vqa.py`；版本与模板绑定待确认 | PRJ-R-01、PRJ-R-04、PRJ-R-12 |
| 底座模型 | HuatuoGPT-Vision-7B-Qwen2.5VL（BF16） | **缺失** | 分享包 `base_model` 目录为空；来源、revision、license、SHA-256、到位时间待确认 | PRJ-R-03 |
| Adapter | TGST LoRA adapter（rank 8、alpha 16） | 待确认 | 来源、训练版本/日期、license、SHA-256、格式 | PRJ-R-03、PRJ-R-12 |
| 推理栈 | vLLM / bitsandbytes / transformers / torch / CUDA | 待确认 | 版本组合需在目标机验证并锁定（W3 环境手册、G1 基线） | PRJ-R-02、PRJ-R-03 |
| 后端依赖 | FastAPI / Pydantic / SQLAlchemy / Alembic / DCMTK 等 | 待确认 | 许可证、版本锁定、DCMTK 集成与分发合规 | PRJ-R-13 |
| 测试/演示数据 | 分享包黄金集（10 例） | 待确认 | 来源/授权/脱敏状态、存放位置、版本 | PRJ-R-10 |
| 目标环境 | Windows + WSL2 Ubuntu + NVIDIA GPU | 待确认 | 目标机到位时间（2026-12-27 前）与配置基线 | PRJ-R-02 |

## 3. 模板与提示词

### 3.1 结构化模板

- 文件：`template.json`（作者分享包提供）。
- 已知规格：94 个字段，左肺 47、右肺 47；层级为「肺 → 左/右肺 → 病灶 → 属性」。
- 已知问题：VQA 选项全部含 `other`，模板不含；10 例中 18 个右肺字段无 VQA 覆盖。
- 版本规则：模板使用 `MAJOR.MINOR.PATCH`；`other` 启用/禁用属于 MAJOR 破坏性变更，需临床顾问 + AI 集成 + 测试评审（开发规范 9.4、ADR-0004）。
- 待确认项：
  - [ ] 包内 `template.json` 的实际版本号、文件位置、SHA-256；
  - [ ] 最终版本与选项对齐方案（尤其 `other`）及临床顾问确认结论；
  - [ ] JSON Schema 与加载校验规则（字段路径唯一、左右肺各 47、选项非空、依赖无环）。

详见 [`manifests/templates.yaml`](../../manifests/templates.yaml)。

### 3.2 提示词

- 现状：FRG 提示词内嵌在 `generate_report.py`，VQA 提示词内嵌在 `generate_vqa.py`，STC 复用 VQA 提示词；**没有独立 prompt 文件**。
- 待确认项：
  - [ ] 提示词所在脚本的完整路径、文件版本/校验值；
  - [ ] 提示词独立版本及与模板版本的绑定关系；
  - [ ] 抽出为版本化文件/常量的计划（ADR-0004 后续行动）。

详见 [`manifests/prompts.yaml`](../../manifests/prompts.yaml)。

### 3.3 G1 测试快照与 W4 最终确认

- **G1（2026-12-31）测试前**，固定包内模板与 FRG、VQA、STC 提示词的测试快照。在清单中记录可追溯的版本、来源和校验值，绑定模板 ID 与版本。将当次清单快照、已知差异和测试结果附在回归报告中，保留原始记录。
- **嵌入式提示词**使用 `source.checksum` 校验整个来源脚本，另在报告中记录提示词所在函数或常量。STC 复用 VQA 的脚本快照。抽取独立提示词后，用资产的 `checksum` 和 `size_bytes` 记录原文校验值与字节数，避免把脚本其他改动算作提示词变更。
- **W4 结束前（2027-01-03）**，确认最终版本、绑定关系和选项差异。对齐前禁用 `other`。若未按期确认，继续使用包内快照进行 FRG 与 STC 全模板遍历，仅顺延未覆盖字段验证与最终验收。后续更换版本须按 ADR-0004 重新回归。

## 4. 模型与 Adapter

### 4.1 底座模型

- 名称：HuatuoGPT-Vision-7B-Qwen2.5VL，BF16。
- 当前状态：**分享包 `base_model` 目录为空**，需从 Hugging Face 下载或由作者提供（计划书 1.4）。
- 确认期限：**2026-12-20 前确认**（计划书 8.7 表 9）。
- 待确认项：
  - [ ] 官方来源（确切仓库 ID / 内部交付地址）及是否 gated；
  - [ ] revision / commit hash、文件清单、总大小；
  - [ ] 格式为 `safetensors`；是否需要 `trust_remote_code=True`（默认必须 `false`，若需要另行安全评审）；
  - [ ] license 名称、原文链接、与 MIT/项目用途兼容性结论（不确定时由技术负责人评估并记录 ADR）；
  - [ ] SHA-256 校验值（官方提供或本地下载后计算）、本地受控目录路径；
  - [ ] 到位方式与预计日期（官方下载 / 作者离线包 / 镜像）。

详见 [`manifests/models.yaml`](../../manifests/models.yaml)。

### 4.2 Adapter

- 名称：TGST LoRA adapter；rank 8、alpha 16，作用于注意力 `q_proj` / `v_proj`（ADR-0003）。
- 待确认项：来源、资产版本、训练版本/日期、license、SHA-256、文件大小、格式与放置路径。G1 测试前完成底座和 Adapter 的下载、许可确认及校验，二进制不入 Git。

### 4.3 推理栈与运行环境（版本基线）

| 组件 | 计划/基线 | 当前状态 |
|---|---|---|
| Python | 3.12（conda 环境 `ags-pxdr`，不得在 conda 内再建 venv） | 待搭建（W3） |
| vLLM + bitsandbytes | 底座加载时量化为 NF4 4-bit，挂载 LoRA（主路径） | 待目标机验证 |
| Transformers + bitsandbytes | NF4（vLLM 不兼容时降级路径） | 备用 |
| torch / CUDA / 驱动 | 按目标机 CUDA/驱动验证后锁定；WSL2 使用 Windows 驱动 | 待记录 |
| 模型加载安全 | 仅本地受控目录、`safetensors`、SHA-256 校验、`trust_remote_code=False` | 待验证 |

## 5. 工程依赖与许可证（后端视角）

> 新增依赖须说明用途、许可证与维护状态，必须兼容项目 MIT 许可证，锁定版本（开发规范 2.1）。以下许可证列需逐项核对官方仓库/许可证文件后填写，当前统一标记为待确认，避免未经验证的结论。

| 依赖 | 计划版本/基线 | 用途 | 许可证 | 风险/备注 |
|---|---|---|---|---|
| FastAPI + Pydantic v2 | 基线 | 本地 HTTP API、请求/响应校验、OpenAPI | 待确认 | 仅绑定 `127.0.0.1` + 令牌认证 |
| SQLAlchemy 2.x + Alembic | 基线 | ORM 与数据库迁移 | 待确认 | SQLite 批处理迁移限制 |
| SQLite | 演示版 | 本地病例库 | 待确认 | 后续迁移 PostgreSQL 需另行 ADR |
| Uvicorn | 基线 | 本地应用服务 | 待确认 | 模型服务独立进程/端口 |
| DCMTK | 首选 | DICOM 解析/LUT/渲染 | 待确认（需评估分发合规） | C++ 绑定/打包成本；备选 GDCM + 自研 LUT |
| PDF 路线（WeasyPrint/reportlab 或 XML+XSLT+XSL-FO+FOP） | 待 Spike 定稿 | 报告导出 | 待确认 | ADR-0010，W16 前定稿 |
| Node 22 / pnpm / React 18 / TypeScript / Ant Design 5 / Electron | 前端基线 | 前端与桌面封装 | 待确认（前端 owner） | 仅做许可证兼容性交叉检查 |

## 6. 数据与测试资产

| 资产 | 说明 | 状态/待确认项 |
|---|---|---|
| 分享包黄金集 | 计划书提到当前 10 例；开发规范 6.5 演示版至少覆盖分享包 10 例 | 2026-12-27 前确认来源、授权、脱敏状态、存放位置与版本（INV-07） |
| 测试 fixture | 小样本、合成/脱敏；大样本放外部存储并用环境变量引用 | 随 W5 起测试建立，禁止提交真实 DICOM/PHI |
| 演示数据 | 合成/脱敏/授权数据，不得使用真实患者数据 | 待确认完整性和场景覆盖（G5 前，INV-08） |

**黄金集使用前提**：测试负责人和项目经理在首次使用前核对授权与脱敏证据。若到期仍未确认，按 PRJ-R-10 上报，仅用合成数据做流程冒烟测试。G1 报告列明未完成的黄金集回归项、责任人和补测时间，不能据此判定黄金集回归通过。

## 7. 待办与确认期限

INV-07 的 2026-12-27 是为 G1 留出测试时间的建议内部期限。所有测试依赖均须在相应测试开始前就绪。

| 编号 | 事项 | 期限 | 责任角色 | 关联风险 | 状态 |
|---|---|---|---|---|---|
| INV-01 | 确认底座来源、revision、license、校验值获取方式和到位时间 | **2026-12-20** | AI 集成 / 后端 + 项目经理（作者沟通） | PRJ-R-03 | 开放 |
| INV-02 | 底座与 adapter license 兼容性结论（含上游模型条款） | 2026-12-20（初判）/ G1 前 | 技术负责人 | PRJ-R-03 | 开放 |
| INV-03 | 固定模板快照，确认最终版本、`other` 对齐及 18 个未覆盖字段 | 2026-12-31（G1 测试前）/ 2027-01-03（最终确认） | AI 集成 / 临床顾问 | PRJ-R-01 | 开放 |
| INV-04 | 固定提示词快照，确认独立版本与模板绑定 | 2026-12-31（G1 测试前）/ 2027-01-03（最终确认） | AI 集成 | PRJ-R-01、PRJ-R-12 | 开放 |
| INV-05 | 目标机 Windows/WSL2/GPU/驱动/CUDA 环境基线 | 2026-12-27（目标机到位） | AI 集成 / 后端 | PRJ-R-02 | 开放 |
| INV-06 | 后端依赖许可证核对与版本锁定（含 DCMTK） | 2027-01-29（G2 前） | 后端 | PRJ-R-13 | 开放 |
| INV-07 | 黄金集来源、使用授权、脱敏状态、存放位置及版本确认 | 2026-12-27（G1 测试前） | 测试 / 项目经理 | PRJ-R-10 | 开放 |
| INV-08 | 核对演示数据完整性及正常、单病灶、多病灶、异常图像、模型失败场景覆盖 | 2027-06-04（G5 前） | 测试 / 项目经理 | PRJ-R-10 | 开放 |

## 8. 确认方式与证据要求

- 未核实的值用 `null` 表示。`source.file` 记录来源文件名，`storage.path` 仅填受控存放路径。资产 `version`、上游 `source.revision` 和 Adapter `training_version` 分别记录。确认后更新清单状态和 `confirmed_at`，并在对应待办中链接证据。

- 每项确认需保留可追溯证据：官方链接/模型卡/license 原文、revision/commit hash、文件列表、`sha256sum` 输出、作者回复或会议结论；证据放 PR/issue/文档链接，不贴密钥、token、PHI。
- 不采用来源不明的第三方转载权重（安全基线 SEC-SUP-05）；模型清单需满足 SEC-MODEL-01（本地受控目录、`safetensors`、SHA-256、禁止 pickle）。
- 许可证结论以技术负责人评估为准；无法确认合规时记录 ADR 或风险。

## 9. 变更记录

| 版本 | 日期 | 修改人 | 说明 |
|---|---|---|---|
| v0.1 | 2026-12-18 | 后端 | W2 初稿：建立资料清单与 manifests 初始结构 |
| v0.2 | 2026-12-18 | 后端 | 明确 G1 测试快照、黄金集使用前提与 W4 最终确认期限，补充演示数据核对 |

## 10. 参考

- 《AGS_PXDR 项目计划书 V1.0》1.4、6.2、8.1、8.2 表 5、8.4 表 7、8.7 表 9、8.9
- `docs/development-standards.md` 2.1、8.5、9.4、9.5、11.2
- `docs/adr/0003-local-inference-stack.md`、`docs/adr/0004-template-and-prompt-versioning.md`、`docs/adr/0005-data-persistence-and-migrations.md`
- `docs/security.md` 3.7 SEC-MODEL、3.8 SEC-SUP
- `docs/planning/risk-register.md`（风险登记）
- `manifests/models.yaml`、`manifests/templates.yaml`、`manifests/prompts.yaml`
