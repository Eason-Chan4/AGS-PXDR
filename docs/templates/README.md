# 模板文件索引

本目录存放项目流程模板。GitHub 原生 PR/issue 模板放在 `.github/`，以便自动加载；其余记录类模板放在本目录。

## 索引

| 模板 | 位置 | 用途 |
|---|---|---|
| PR 模板 | [`../../.github/PULL_REQUEST_TEMPLATE.md`](../../.github/PULL_REQUEST_TEMPLATE.md) | 所有 PR 的默认描述模板 |
| Bug 报告 | [`../../.github/ISSUE_TEMPLATE/bug_report.md`](../../.github/ISSUE_TEMPLATE/bug_report.md) | 缺陷报告 |
| 功能/变更请求 | [`../../.github/ISSUE_TEMPLATE/feature_request.md`](../../.github/ISSUE_TEMPLATE/feature_request.md) | 功能、改进、范围变更 |
| ADR 模板 | `docs/adr/template.md` | 架构决策记录（随 ADR 目录提交） |
| 数据变更记录 | [`change-record.md`](./change-record.md) | DB/模板/提示词/模型/配置/API/设计令牌变更 |
| 测试报告 | [`test-report.md`](./test-report.md) | 单元/集成/E2E/模型/性能/安全测试汇总 |
| Gate 评审报告 | [`gate-report.md`](./gate-report.md) | G1–G9 评审与决策 |
| 安全评审 | [`security-review.md`](./security-review.md) | 安全敏感 PR/设计的专项评审 |
| 风险接受 | [`risk-acceptance.md`](./risk-acceptance.md) | 例外、残余风险与到期复审 |
| 安全事件记录 | [`incident-record.md`](./incident-record.md) | 安全事件时间线、处置与复盘 |
| 设计交付（Handoff） | [`design-handoff.md`](./design-handoff.md) | Figma → 前端的交付说明 |
| 发布/演示检查清单 | [`release-checklist.md`](./release-checklist.md) | G5/演示前的发布检查 |
| 安全漏洞报告（私下） | [`security-report.md`](./security-report.md) | 私下提交漏洞，不得开公开 issue 或提交仓库 |

> 安全文档见 `docs/security.md`、`docs/security/test-checklist.md`、`docs/security/incident-response.md`；开发规范见 `docs/development-standards.md`。

## 使用规则

- **不要修改模板来适配单次任务**：复制模板到 issue/PR/记录文件，填写后再提交。
- 模板中的占位符必须替换；不适用项写“不适用”或删除，不要留空。
- 模板内容不得包含 PHI、密钥、真实患者影像或未修复漏洞的利用细节。
- 新增/修改模板走 PR；涉及 PR/安全/Gate 流程的模板变更须技术负责人评审。
- GitHub 原生模板（PR/issue）修改后会影响所有新 PR/issue，变更前先在团队内通告。

## 维护

- 维护人：技术负责人。
- 更新时机：开发规范/ADR 变更、Gate 流程调整、安全事件复盘、GitHub 流程变更。
- 版本：随文档更新；不单独打版本号。
