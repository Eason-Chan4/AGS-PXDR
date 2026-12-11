# 安全文档索引

本目录存放 AGS_PXDR 的安全操作文档。安全政策与红线以 `docs/development-standards.md` 第 10 章为准；本目录提供展开说明、测试清单与事件响应。

| 文档 | 内容 | 使用时机 |
|---|---|---|
| [`../security.md`](../security.md) | 安全目标、资产与威胁模型、SEC 控制要求、Gate 验证、风险接受 | 开发/评审/Gate 前阅读 |
| [`test-checklist.md`](./test-checklist.md) | 快速冒烟 + 详细安全测试清单 + Gate 映射 + 结果签署 | 每个 PR、G1–G5、发布前 |
| [`incident-response.md`](./incident-response.md) | 事件分级、角色、遏制/取证/恢复/通知/复盘、PHI 泄露专项 | 发生或怀疑安全事件时 |

## 维护

- 维护人：技术负责人；测试负责人维护测试清单。
- 更新时机：规范/ADR 变更、新增模块或外部工具、发生安全事件、每个 Gate 前。
- 版本：与主文档同步；变更走 PR，涉及安全红线的变更须技术负责人 + 项目经理评审。
- 原则：文档不得包含 PHI、密钥、真实患者数据或未修复漏洞的利用细节。

## 相关

- 开发规范：`docs/development-standards.md`（PR #1，合并后可用）
- ADR-0007 安全与隐私基线（`docs/adr/0007-security-and-privacy-baseline.md`）
- ADR-0001 本地优先架构（`docs/adr/0001-local-first-desktop-architecture.md`）
