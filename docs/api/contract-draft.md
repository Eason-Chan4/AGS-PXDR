# 前后端接口约定草案（Draft）

| 项目 | 内容 |
|---|---|
| 文档编号 | AGS-PXDR-API-DRAFT-001 |
| 版本 | v0.1-draft |
| 状态 | **草案（WIP）**，仅用于 W2/W3 前后端对齐与前端 mock，不作为最终契约 |
| 日期 | 2026-12-19 |
| Owner | 后端 |
| 评审 | 前端、技术负责人（待评审） |
| 依据 | 项目计划书 3.1/3.2/4.3–4.7/5.x；ADR-0002、ADR-0004、ADR-0005、ADR-0007；开发规范 2.3、6.3、11.2、11.5；`docs/security.md` 3.6 |

> **重要说明**
>
> 1. 本文件是接口设计**草案**，用于提前对齐前后端边界；W5 起 FastAPI 路由落地后，以**代码自动生成的 OpenAPI** 为唯一契约，本文件中的路径、字段、状态码均可能调整（见开发规范 2.3、11.5）。
> 2. 不手写正式 OpenAPI 规格文件；正式 `docs/api/` 内容（OpenAPI、鉴权、错误码、示例）随代码同 PR 更新。
> 3. 本 API 是**前端（Electron/React）↔ 应用服务（FastAPI）**的本地 HTTP API，不含模型服务内部接口（vLLM/推理进程由后端内部调用，另行记录）。
> 4. 所有示例均为合成/占位数据，不得包含 PHI、密钥、真实患者影像或真实报告。
> 5. 标记「待确认」的内容需在接口评审会中与前端、技术负责人确认后再定稿。

---

## 1. 范围

- 服务对象：本地 Electron/React 前端（Windows 主机）与 WSL2 中的 FastAPI 应用服务。
- 通信方式：仅本机回环 HTTP，前端不能直接访问 WSL 文件系统（ADR-0001）。
- 覆盖模块：M1 影像接入与预处理、M2 推理编排与结果、M3 展示、M4 编辑与审阅、M5 病例库、M6 报告导出、M7 系统配置与健康检查。
- 不在本草案范围：模型服务内部 API、vLLM/OpenAI 兼容接口、数据库 schema 细节、部署脚本。

---

## 2. 通用约定（草案）

### 2.1 地址与版本

- Base URL：`http://127.0.0.1:<port>/api/v1`；端口由配置/启动器决定（待 W3 确定）。
- 仅绑定 `127.0.0.1`，不得监听 `0.0.0.0` 或暴露到局域网（SEC-API-01、ADR-0001）。
- API 版本前缀 `/api/v1`；破坏性变更显式版本化并通过评审。

### 2.2 认证与请求头

- 本地 API 使用随机令牌/会话认证（SEC-API-02），草案约定请求头：

```http
Authorization: Bearer <local_token>
Content-Type: application/json
Accept: application/json
```

- 令牌下发方式（启动器/后端本地文件/其他）待确认；不得写入 URL、日志或仓库。
- 未认证/无权限返回 `401`/`403`；CORS、Origin、Host 校验只允许本地 UI 来源（SEC-API-03、SEC-API-06）。
- 长任务/写操作可带 `Idempotency-Key: <uuid>`（幂等键，建议用于建案、启动推理、导出）。

### 2.3 数据格式

- 请求/响应：JSON UTF-8；字段名统一 `snake_case`。
- 时间：UTC、ISO 8601 字符串（如 `2026-12-19T08:00:00Z`），仅展示层转本地时区（开发规范 2.1）。
- 文件上传：`multipart/form-data`；影像文件下载接口返回二进制流或受控临时 URL（方式待确认）。
- ID：字符串（不透明）；日期 `YYYY-MM-DD`；枚举值使用英文小写/蛇形（如 `pending_review`）。
- 分页（列表接口草案）：`page`（默认 1）、`page_size`（默认 20，最大 100），返回 `items`、`total`、`page`、`page_size`。

### 2.4 错误结构

统一错误响应，不泄露堆栈、SQL、内部路径或 PHI：

```json
{
  "code": "VALIDATION_ERROR",
  "message": "请求参数不合法：缺少 exam_date",
  "details": {
    "field": "exam_date"
  },
  "correlation_id": "req-7f3a9c2e"
}
```

| HTTP | `code` 示例 | 说明 |
|---|---|---|
| 400 | `BAD_REQUEST` | 请求格式/参数错误 |
| 401 | `UNAUTHORIZED` | 缺少或无效令牌 |
| 403 | `FORBIDDEN` | 无权限操作（如医生修改管理员配置） |
| 404 | `NOT_FOUND` | 病例/任务/节点不存在 |
| 409 | `CONFLICT` | 状态冲突（如已确认病例被锁定、版本过期、重复任务） |
| 413 | `PAYLOAD_TOO_LARGE` | 上传/请求超出限制（SEC-API-04） |
| 415 | `UNSUPPORTED_MEDIA_TYPE` | 非 DICOM(DX/CR/DR)/PNG/JPEG 等不支持格式 |
| 422 | `VALIDATION_ERROR` | Pydantic 校验失败 |
| 429 | `RATE_LIMITED` | 请求过于频繁 |
| 500 | `INTERNAL_ERROR` | 服务内部错误（通用信息 + `correlation_id`） |
| 503 | `MODEL_UNAVAILABLE` | 模型服务不可用/加载失败/显存不足 |
| 504 | `INFERENCE_TIMEOUT` | 推理超时（可重试一次，见计划书 M2） |

> 具体错误码集合以后端 Pydantic/异常处理实现为准；`message` 面向界面展示，建议中文、可操作。

---

## 3. 核心资源与状态枚举（草案）

### 3.1 Case（病例）

| 字段（草案） | 类型 | 说明 |
|---|---|---|
| `case_id` | string | 病例 ID，服务端生成 |
| `patient_id` | string | 脱敏 ID（禁止直接身份信息，见 ADR-0009） |
| `exam_date` | string(date) | 检查日期 |
| `modality` | enum | `DX` / `CR` / `DR` / `PNG` / `JPEG`（按影像类型） |
| `views` | array | 影像/视图摘要（正位/侧位等） |
| `department` / `device` | string? | 科室/设备（脱敏后元数据） |
| `status` | enum | `draft`（草稿）/ `reviewed`（已审阅）/ `confirmed`（已确认，锁定） |
| `model_versions` | object | 模型/adapter/模板/提示词版本与耗时、警告 |
| `latest_task_id` | string? | 最近一次推理任务 |
| `created_at` / `updated_at` | string(datetime) | UTC |

### 3.2 Image / 预处理结果

| 字段（草案） | 类型 | 说明 |
|---|---|---|
| `image_id` | string | 影像 ID |
| `view` | string? | 视图（正位/侧位等，待与影像元数据对齐） |
| `modality` | string | DX/CR/DR/PNG/JPEG |
| `preprocessing` | object | 预处理参数与版本（窗宽窗位、反相、裁剪、缩放 224×224 等） |
| `quality_warnings` | array | 质量警告（模糊、曝光、旋转、裁切等），不阻断 |
| `files` | object | 原图/预处理图/缩略图的获取方式（接口或 URL，待确认） |
| `metadata` | object | 脱敏后的 DICOM/图像元数据摘要 |

### 3.3 InferenceTask（推理任务）

| 字段（草案） | 类型 | 说明 |
|---|---|---|
| `task_id` | string | 任务 ID |
| `case_id` | string | 所属病例 |
| `mode` | enum | `frg` / `stc` / `both`（一次启动两者时用 `both`，先 FRG 后 STC） |
| `status` | enum | `queued` / `running` / `succeeded` / `failed` / `cancelled` / `partial`（FRG/STC 单边失败降级） |
| `frg_status` / `stc_status` | enum? | 各自子状态（可选，便于部分失败展示） |
| `stc_progress` | object? | `current_node_id`、`answered_nodes`、`total_nodes`、`skipped_nodes`、`percent` |
| `result_refs` | object? | 报告/结构化树结果的获取入口 |
| `versions` | object | 模型/adapter/模板/提示词版本、量化配置 |
| `timings` | object | 总耗时/分阶段耗时（秒或毫秒，字段名待统一） |
| `warnings` | array | 推理/校验告警（如非法输出重试、待核对） |
| `error` | object? | 统一错误结构（失败时） |
| `created_at` / `started_at` / `finished_at` | string(datetime)? | UTC |

状态语义（草案，需与 UI 对齐）：

- `queued`：已创建未开始；
- `running`：执行中（FRG 先出，STC 逐节点填充）；
- `succeeded`：请求的全部输出成功；
- `partial`：仅一种输出成功（如 FRG 成功、STC 失败，或反之），界面需分别展示成功/失败部分；
- `failed`：整体失败；`cancelled`：用户取消（已产生部分结果是否保留需确认规则）。

### 3.4 StructuredTree / 树节点

树按「肺 → 左/右肺 → 病灶 → 属性」层级组织；模板 `template.json` 共 94 字段（左右肺各 47）。

节点字段（草案）：

| 字段 | 类型 | 说明 |
|---|---|---|
| `node_id` | string | 节点 ID（唯一；建议对应模板字段路径） |
| `path` | string | 模板路径（稳定标识） |
| `parent_path` | string? | 父节点路径 |
| `depth` / `level` | int / enum | 层级（肺/侧/病灶/属性；名称待定） |
| `label` | string | 中文/英文显示标签（文案来源待定） |
| `state` | enum | 语义状态，见下表 |
| `value` | string? | 当前选项值（选项集合以模板版本为准） |
| `ai_value` | string? | 模型原始/初始值（保留用于对比与审计） |
| `confidence` | number? | 置信度/分数（如模型提供） |
| `warnings` | array | 校验/一致性/待核对警告 |
| `is_edited` | boolean | 医生是否修改过 |
| `consistency` | enum? | 与 FRG 报告的一致性状态（如 `consistent` / `conflict` / `unknown`） |

**语义状态（必须与数据结构和 UI 视觉状态一致，不得把未评估显示为正常）**：

| `state` | 含义 | 说明 |
|---|---|---|
| `present` | 病灶/属性存在且值合法 | 正常填充 |
| `absent` | 病灶不存在 | 子节点清空/跳过（级联） |
| `false` | 属性为否/假 | 与 `absent`、空值严格区分 |
| `null` | 空值/不适用/未评估 | 需明确派生场景，不能显示为“正常” |
| `other` | 超出预定义类别 | **仅在模板与 VQA 选项对齐后启用**；当前草案默认禁用 |
| `pending_review` | 待人工核对 | 非法输出重试失败/一致性冲突等 |
| `failed` | 推理或校验失败 | 界面需标红/提示，不应伪装成正常值 |
| `skipped` | 因父节点 `absent` 被剪枝跳过 | 与 `absent` 区分；不计入应作答节点 |

> 细化约定（待确认）：`null` 是否拆分为 `not_evaluated` / `empty` / `not_applicable`；`failed` 与 `pending_review` 的边界；`other` 的 `other_note` 字段；医生“不确定”标记如何存储。

### 3.5 Report / 版本

| 字段（草案） | 类型 | 说明 |
|---|---|---|
| `report_id` | string | 报告 ID |
| `case_id` | string | 所属病例 |
| `version` | int/string | 报告版本号（确认后锁定，修订新建版本并记录原因） |
| `status` | enum | `draft` / `reviewed` / `confirmed`（与病例状态机对应） |
| `content` | string | 当前 Findings 正文（模型输出为英文；界面中文，是否翻译待定） |
| `ai_original_content` | string? | 模型原始输出（保留用于对比/追溯） |
| `edited_by` / `edited_at` | string? / datetime? | 审阅/编辑者与时间（审计字段） |
| `consistency_conflicts` | array | 树/报告不一致项（节点路径、片段/位置、级别），供界面跳转提示 |
| `model_versions` | object | 本报告关联的模型/adapter/模板/提示词版本 |
| `locked` | boolean | 已确认后只读 |

> 医生修改树节点/报告时，接口需同时区分 `ai_value` 与当前编辑值，不覆盖模型原始输出；确认后修改需新建版本并记录原因（计划书 M4）。

### 3.6 版本信息（病例级追溯）

每次病例记录（计划书 6.2、ADR-0004、ADR-0005）：

```json
{
  "model": {"name": "HuatuoGPT-Vision-7B-Qwen2.5VL", "version": "待确认"},
  "adapter": {"version": "待确认"},
  "template": {"id": "template-lung-structured", "version": "待确认"},
  "prompt": {"frg": "待确认", "stc": "待确认"}
}
```

实际字段命名以之后 manifest/schema 为准；示例中的“待确认”不是有效数据。

---

## 4. 接口清单（草案，按阶段/优先级）

> 路径、方法与字段均为草案；`P0` 为 G2（2027-01-29，FRG 端到端）优先，`P1` 为 G3/G4 相关，`P2` 为后续模块。

### 4.1 系统与健康检查

| 方法 | 路径 | 说明 | 优先级 |
|---|---|---|---|
| GET | `/health` | 服务健康检查（可含 GPU/模型/数据库/磁盘摘要，是否需认证待确认） | P0 |
| GET | `/system/info` | 应用/模型/模板版本信息、显示用途 | P1 |
| GET | `/config` / PATCH `/config` | 配置读取/更新（医生只读、管理员可改；待细化） | P2 |

### 4.2 M1 影像接入与预处理

| 方法 | 路径 | 说明 | 优先级 |
|---|---|---|---|
| POST | `/cases` | 新建病例（脱敏 ID、检查信息）→ `case_id` | P0 |
| POST | `/cases/{case_id}/images` | 上传/导入影像（multipart 或受控路径，待确认），解析、校验、预处理；支持 1–2 张、正侧位配对，缺侧位允许单图并提示 | P0 |
| GET | `/cases/{case_id}/images/{image_id}` | 影像元数据、预处理参数、质量警告 | P0 |
| GET | `/cases/{case_id}/images/{image_id}/file` | 获取原图/预处理图/缩略图（`kind` 参数，二进制流或 URL，待确认） | P0 |
| PATCH | `/cases/{case_id}/images/{image_id}/preprocess` | 手动调整裁剪/窗宽窗位等（如前端提供交互） | P1 |

异常：不支持格式/非胸片 `415`；损坏/解码失败给出明确提示；质量不合格返回警告而不阻断（由医生决定继续/重传）。

### 4.3 M2 推理编排与进度

| 方法 | 路径 | 说明 | 优先级 |
|---|---|---|---|
| POST | `/cases/{case_id}/inference` | 启动推理，请求体 `{"mode":"both"|"frg"|"stc"}`（默认 `both`：先 FRG 后 STC）；返回 `202` + `task_id` | P0 |
| GET | `/tasks/{task_id}` | 查询任务状态、进度摘要、结果引用、错误/警告 | P0 |
| GET | `/tasks/{task_id}/events` | SSE 进度流（`text/event-stream`）；FRG 先出、STC 节点逐个更新；建议同时保留轮询兜底（见第 5 节） | P0 |
| POST | `/tasks/{task_id}/cancel` | 取消任务（已产生结果保留策略待确认） | P1 |
| GET | `/cases/{case_id}/inference/latest` | 获取病例最近一次任务摘要（或并入 workspace） | P0 |

HTTP 状态：启动返回 `202 Accepted`；模型不可用 `503 MODEL_UNAVAILABLE`；超时 `504 INFERENCE_TIMEOUT`；同病例重复启动的并发规则待确认（建议返回 `409` 或复用运行中任务）。

### 4.4 M3 展示（聚合读取）

| 方法 | 路径 | 说明 | 优先级 |
|---|---|---|---|
| GET | `/cases/{case_id}/workspace` | 病例工作区聚合：影像/预处理预览、树、报告、任务进度、版本信息、一致性冲突；减少前端拼装 | P0 |
| GET | `/cases/{case_id}/tree` | 结构化树（可单独刷新/轮询） | P0 |
| GET | `/cases/{case_id}/report` | 报告内容（只读/当前版本） | P0 |
| GET | `/cases/{case_id}/consistency` | 树/报告一致性检查结果（如不并入 workspace） | P1 |

### 4.5 M4 编辑与审阅

| 方法 | 路径 | 说明 | 优先级 |
|---|---|---|---|
| PATCH | `/cases/{case_id}/tree/nodes/{node_id}` | 修改节点选项/状态/备注/不确定标记；`absent` 级联清空子节点并二次确认（校验放后端 service 兜底） | P1 |
| PUT / PATCH | `/cases/{case_id}/report` | 保存报告草稿（自动保存/手动保存；版本并发控制字段待定） | P1 |
| POST | `/cases/{case_id}/report/confirm` | 提交审阅/确认；确认后锁定（`409` 处理并发/状态冲突） | P1 |
| POST | `/cases/{case_id}/revisions` | 已确认病例修订：新建版本并记录原因 | P1 |
| DELETE | `/cases/{case_id}/ai-result` | 拒绝 AI 结果并清空（改为医生手工书写；需确认是否保留审计与原始输出） | P1 |
| GET | `/cases/{case_id}/versions` | 版本历史（报告/树/模型版本关联） | P1 |
| GET | `/cases/{case_id}/audit` | 审计记录（操作者、时间、修改前后、确认状态） | P1 |

> 编辑规则提示：树和报告是两个独立视图，不把树的值自动写成报告；一致性只提示不自动覆盖；审计记录信息不得含 PHI 明文到日志（审计库按本地数据管理）。

### 4.6 M5 病例库与历史管理

| 方法 | 路径 | 说明 | 优先级 |
|---|---|---|---|
| GET | `/cases` | 列表/检索：`case_id`、`patient_id`、`date_from`、`date_to`、`status`、`finding_tag`、`keyword`、`page`、`page_size`（具体支持字段待确认） | P1 |
| GET | `/cases/{case_id}` | 病例基础信息 + 状态 + 版本摘要（详情可走 workspace） | P1 |
| DELETE | `/cases/{case_id}` | 软删除（二次确认；保留期可配置；审计） | P1 |
| POST | `/cases/{case_id}/export-package` | 导出/导入病例包（P2，格式待定） | P2 |

### 4.7 M6 报告预览与导出

`POST /cases/{case_id}/exports` 生成 PDF/导出报告；`GET /exports/{export_id}` 查状态；`GET /exports/{export_id}/file` 下载/预览（支持打印）。均为 P2，PDF 技术路线待 ADR-0010 W16 定稿；需记录报告版本/导出人/时间。

### 4.8 M7 系统配置与运维

模型/模板配置读取、日志/诊断包导出、启动/关闭状态等接口在 W17 前后细化；普通医生不得修改模型/模板路径，配置变更记审计。

---

## 5. 进度事件（SSE）与轮询兜底（草案）

建议演示版采用 **REST + SSE** 推送推理进度：FRG 先返回报告，STC 逐节点更新树；同时保留 `GET /tasks/{task_id}` 轮询兜底（前端也可先实现轮询，但事件数据结构保持一致）。

事件类型示例（字段名为草案）：

```text
event: task.started
data: {"task_id":"t-001","mode":"both","started_at":"2026-12-19T08:00:00Z"}

event: report.ready
data: {"task_id":"t-001","report_id":"r-001"}

event: tree.node_updated
data: {"task_id":"t-001","node_id":"left.1.2","path":"left.1.2","state":"present","value":"...","seq":12}

event: task.progress
data: {"task_id":"t-001","stage":"stc","answered_nodes":12,"total_nodes":94,"skipped_nodes":3,"current_node_id":"left.1.3","seq":13}

event: task.completed
data: {"task_id":"t-001","status":"succeeded","timings":{"total_ms":123456}}

event: task.failed
data: {"task_id":"t-001","status":"partial","error":{"code":"INFERENCE_TIMEOUT","message":"..."}}
```

约定（待确认）：

- 每个事件带递增 `seq`（或事件 ID），断线重连后用 `Last-Event-ID`/`since_seq` 或重新 `GET /tasks/{task_id}` 恢复当前状态；
- 节点更新事件可做节流/批量（避免 94 节点高频刷新）；失败任务保留已产生部分结果（FRG/STC 单边失败降级）；
- 取消/超时/显存不足统一通过错误结构表达，前端展示明确提示。

---

## 6. 关键工作流示例（草案）

### 6.1 新建检查与生成报告（G2 闭环）

1. `POST /cases` 创建病例 → `case_id`；
2. `POST /cases/{case_id}/images` 上传影像（multipart），返回 `image_id`、预处理预览与质量警告；
3. `POST /cases/{case_id}/inference` `{"mode":"both"}` → `202` + `task_id`；
4. 订阅 `GET /tasks/{task_id}/events`（或轮询 `GET /tasks/{task_id}`）：先收到 `report.ready`，再收到 `tree.node_updated`；
5. `GET /cases/{case_id}/workspace` 获取影像、树、报告、版本与一致性冲突；
6. 医生审阅、编辑、保存草稿、确认（P1 接口）；
7. 导出/打印（P2 接口）。

### 6.2 示例：`GET /cases/{case_id}/workspace`（仅示意，非最终字段）

```json
{
  "case": {"case_id": "case-demo-001", "patient_id": "anon-0001", "exam_date": "2026-12-19", "status": "draft"},
  "images": [{"image_id": "img-001", "view": "frontal", "modality": "CR", "quality_warnings": []}],
  "task": {"task_id": "task-001", "mode": "both", "status": "partial", "frg_status": "succeeded", "stc_status": "failed", "stc_progress": {"answered_nodes": 40, "total_nodes": 94}},
  "report": {"report_id": "rpt-001", "version": 1, "status": "draft", "content": "Synthetic example findings text. AI-assisted, requires physician review."},
  "tree": {"template_id": "template-lung-structured", "nodes": [{"node_id": "left.1", "path": "left.1", "state": "pending_review", "value": null}]},
  "consistency_conflicts": [],
  "versions": {"model": "待确认", "adapter": "待确认", "template": "待确认", "prompt": "待确认"}
}
```

---

## 7. 待与前端/技术负责人确认的问题

| 编号 | 问题 | 建议/选项 | 负责人 |
|---|---|---|---|
| Q-01 | 影像查看实现：计划书 4.1/M3 提到 Qt+OpenGL，但 ADR-0002 已定 React + TS + Electron | 明确用前端渲染（canvas/WebGL）还是后端渲染成图下发；必要时补 ADR | 技术负责人 / 前端 / 后端 |
| Q-02 | 进度推送：SSE、WebSocket 还是轮询 | 建议 REST + SSE + 轮询兜底；若前端先做轮询也可 | 前端 / 后端 |
| Q-03 | 文件导入：前端 multipart 上传，还是传本地路径由后端读取 | WSL2 下涉及 Windows→WSL 路径映射与白名单；建议 multipart 或受控路径导入，不要 base64 塞 JSON | 前端 / 后端 |
| Q-04 | 节点编辑级联（`absent` 清空子节点）由前端还是后端校验 | 前端二次确认 + 后端 service 兜底 | 前端 / 后端 |
| Q-05 | 树节点状态枚举细化（`null` 是否拆分为 `not_evaluated`/`empty`/`not_applicable`，`failed` 与 `pending_review` 边界，医生“不确定”标记） | 需要与 M3/M4 视觉状态一一对应 | 前端 / 后端 / AI 集成 |
| Q-06 | 认证令牌下发方式、端口、CORS 允许来源 | 启动器/后端本地注入；仅 127.0.0.1 | 后端 / 前端 |
| Q-07 | 树/报告一致性冲突的数据结构与跳转定位 | 冲突列表 + 节点路径/报告片段位置；不自动覆盖 | 前端 / 后端 / AI 集成 |
| Q-08 | 报告自动保存与版本并发控制（草稿版本/ETag/version 字段） | 待 M4 细化 | 前端 / 后端 |
| Q-09 | 列表检索字段/排序/分页上限；前端 mock 方案（MSW 等） | 后端提供字段示例，前端先用 mock 并行 | 前端 / 后端 |
| Q-10 | `other` 未对齐前是否完全禁用、`other_note` 字段 | 按 ADR-0004，对齐前禁用 | AI 集成 / 临床顾问 / 后端 |
| Q-11 | 失败节点/未评估节点的界面展示 | 不得显示为正常；需与 M3 视觉状态对齐（计划书 M3） | 前端 / 后端 |

---

## 8. 后续演进与变更管理

- W3：环境搭建期间确定端口、认证、启动流程；
- W4/G1（2026-12-31）：模型侧版本/资产就绪，不依赖本 API 草案；
- W5 起：FastAPI 路由与 Pydantic 模型落地；**同一 PR** 更新 `docs/api/`、鉴权、错误码、示例；OpenAPI 自动生成并纳入 CI（ADR-0002 后续行动）；
- 前端基于 OpenAPI 生成/校验 TypeScript 类型；破坏性变更显式版本化并评审；
- API 数据契约变更按 `docs/templates/change-record.md` 记录（类型选 API）。

## 9. 变更记录

| 版本 | 日期 | 作者 | 说明 |
|---|---|---|---|
| v0.1-draft | 2026-12-19 | 后端 | 初稿：通用约定、核心资源/状态草案、接口清单（按 G2 优先级）、SSE/轮询、待确认问题 |

## 10. 参考

- 《AGS_PXDR 项目计划书 V1.0》3.1、3.2、4.3–4.7、5.1–5.3、6.2
- `docs/adr/0001-local-first-desktop-architecture.md`、`0002-application-tech-stack.md`、`0004-template-and-prompt-versioning.md`、`0005-data-persistence-and-migrations.md`、`0007-security-and-privacy-baseline.md`、`0009-dicom-parsing-and-preprocessing.md`
- `docs/development-standards.md` 2.1、2.3、2.6、5.3、6.3、11.2、11.3、11.5
- `docs/security.md` 3.6 SEC-API、3.7 SEC-MODEL、10.4
- `docs/templates/change-record.md`
- `docs/planning/asset-inventory.md`、`docs/planning/risk-register.md`
