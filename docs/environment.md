# 环境手册

| 项目 | 内容 |
|---|---|
| 文档编号 | AGS-PXDR-ENV-001 |
| 版本 | 0.1.0 |
| 状态 | 草案（结构） |
| 更新日期 | 2026-12-19 |
| 适用范围 | 开发/演示环境的 Windows + WSL2 + GPU + Python/Node + Figma 配置与基线 |
| 维护 / Owner | 后端 / AI 集成 |
| 依据 | `docs/development-standards.md` 2.5、8.1–8.7、11.2、11.4；ADR-0001、ADR-0002、ADR-0003；《项目计划书 V1.0》7.4、8.2 |
| 关联文档 | [团队开发规范](./development-standards.md)、[安全基线](./security.md)、`docs/runbook.md`（运维手册，另行维护） |

## 摘要

本文档定义 AGS_PXDR 开发与演示环境的组成、版本基线、安装配置、检查与常见问题。当前仅建立文档结构；具体版本号、命令、路径和命令输出需在 **W3 目标机环境搭建与验证后回填**，未确认内容统一标记为“待补充（W3）”。

## 目录

1. 目的与适用范围
2. 环境组成与目标基线
3. Windows 主机与 WSL2
4. Python 与后端环境
5. 模型与推理环境
6. Node、前端与设计协作环境
7. 配置与密钥
8. 环境初始化与检查
9. 常见问题（占位）
10. 环境基线记录与变更记录
11. 参考

## 1. 目的与适用范围

- 读者：新加入的开发/测试/运维成员、部署与演示准备人员。
- 覆盖：开发（Dev）、演示/验收环境的 Windows/WSL2/GPU/Python/Node/Figma 配置。
- 不覆盖：CI 环境细节（使用免费 runner、无 GPU/PHI）、生产环境（不在当前范围）。
- 所有版本与配置值须有来源；不得把个人机器经验直接写成团队基线。

## 2. 环境组成与目标基线

| 组件 | 目标/基线要求 | 来源 | 目标机实测/备注 |
|---|---|---|---|
| Windows 主机 | Windows 10/11 64 位 | 计划书 7.4、ADR-0001 | 待补充（W3） |
| WSL2 | Ubuntu 22.04/24.04 | 计划书 7.4、ADR-0001 | 待补充（W3） |
| GPU | NVIDIA GPU；显存建议 ≥12GB（24GB 更稳妥）；ADR-0003 最低 8GB | 计划书 1.4/7.4、ADR-0003 | 待补充（W3） |
| 驱动/CUDA | WSL2 使用 Windows 已安装驱动；记录驱动与 CUDA 版本 | ADR-0001、8.2 | 待补充（W3） |
| 内存/磁盘 | 内存 ≥16GB；磁盘 ≥30GB（模型+数据） | 计划书 7.4 | 待补充（W3） |
| 显示分辨率 | ≥1920×1080 | 计划书 7.4 | 待补充（W3） |

> 实测列由 W3 环境搭建记录；表格中的“目标/基线要求”不是已验证结果。

## 3. Windows 主机与 WSL2

- 职责：Windows 负责 UI、启动器、文件选择、打印；WSL2 负责应用服务、模型服务、SQLite、文件存储与日志（ADR-0001）。
- 通信：仅 `127.0.0.1` 回环；不监听外部网卡。
- 数据存放：病例/影像/模型输出/PDF 放在 WSL Linux 文件系统；备份到 Windows 磁盘或外部存储。
- 安装步骤、检查命令、Windows/WSL 版本与注意事项：待补充（W3）。

## 4. Python 与后端环境

| 项目 | 约定/基线 | 当前状态 |
|---|---|---|
| Python | 3.12 | 待补充（W3 实测） |
| 虚拟环境 | conda 环境 `ags-pxdr`；不得在 conda 环境内再创建 venv | 已确定（8.2） |
| 依赖锁定 | `requirements.in` + `pip-compile` → `requirements.txt`；开发工具放 `requirements-dev.txt`；提交锁文件 | 待建立（W3/W5） |
| 后端基线 | FastAPI、Pydantic v2、SQLAlchemy 2.x、Alembic、SQLite（演示版）、Uvicorn | 已确定（ADR-0002） |
| 环境变量/配置 | `AGS_*`；默认值 < 配置文件 < 环境变量 < 命令行参数 | 待细化（W3/W5） |

- 禁止全局 `pip install` 污染环境；未锁定版本的 `latest` 不得进入基线（8.2）。
- 安装与验证命令：待补充（W3）。

## 5. 模型与推理环境

| 组件 | 计划/基线 | 验证状态 |
|---|---|---|
| 主路径 | vLLM + bitsandbytes（NF4 4-bit）+ LoRA adapter | 待目标机验证（W3/W4） |
| 降级路径 | Transformers + bitsandbytes（NF4） | 备用 |
| 底座/adapter | HuatuoGPT-Vision-7B-Qwen2.5VL（BF16）+ TGST LoRA（rank 8、alpha 16） | 资产来源、license、SHA-256 待确认（见资产清单，待后续合入） |
| 安全加载 | 仅本地受控目录、`safetensors`、SHA-256 校验、`trust_remote_code=False`、禁止 pickle | 待验证（W4/G1） |

- 模型/adapter 的版本、来源、许可证、SHA-256、路径由资产清单（`manifests/`，待后续合入）维护，本文档只记录环境配置与验证结果。
- 不得在仓库提交模型权重、真实患者影像或密钥（8.4、8.5）。

## 6. Node、前端与设计协作环境

| 组件 | 约定/基线 | 当前状态 |
|---|---|---|
| Node.js | 22 LTS（≥22.12）；由 `.nvmrc` / `package.json engines` 固定 | 待补充（W3） |
| 包管理 | pnpm；版本由 `packageManager` 锁定；提交 `pnpm-lock.yaml` | 待补充（W3） |
| 前端基线 | React 18 + TypeScript + Vite + Ant Design 5；交付期 Electron | 已确定（ADR-0002） |
| 设计协作 | Figma 桌面端 + figwright；`.mcp.json` 仅命令与版本，不含密钥/令牌 | 待补充（W3） |

- Figma 仅用于设计协作，严禁上传真实 DICOM、PHI 或可识别影像（开发规范 3.3）。

## 7. 配置与密钥

- 配置文件建议：`config/app.yaml`、`config/models.yaml`、`config/templates.yaml`；启动时使用 Pydantic Settings 校验并 fail fast（8.3）。
- 密钥不得提交到仓库、issue、PR、日志或截图；`.env` 加入 `.gitignore`，提供 `.env.example` 占位；CI 使用 GitHub Secrets（8.4）。
- 模型下载如需 Hugging Face token，使用本地环境变量/凭据管理器，不写入配置或代码。
- 配置变更记录审计；演示前冻结配置（8.7）。

## 8. 环境初始化与检查

- 初始化步骤（新成员/目标机）：待补充（W3，完成环境搭建后回填，含命令与预期输出）。
- 环境检查脚本：`scripts/doctor.py`（或等价脚本）计划检查 Python/Node/pnpm 版本、CUDA/GPU、显存、模型文件校验和、数据库、磁盘空间、端口占用（8.6）；当前尚未建立。
- 验收标准：按本文档可复现环境，并在目标机通过检查脚本/健康检查。

## 9. 常见问题（占位）

| 现象 | 可能原因 | 处理 | 参考 |
|---|---|---|---|
| WSL 无法识别 GPU | Windows 驱动/CUDA 配置问题 | 待补充（W3） | ADR-0001 |
| 模型加载失败 | 路径/显存/驱动或格式不符 | 待补充（W3/W4） | 计划书 4.2、ADR-0003 |
| 端口被占用 | 上次服务未退出 | 待补充（W3） | 计划书 5.3 |

> 详细运维流程见 `docs/runbook.md`（结构独立维护）。

## 10. 环境基线记录与变更记录

| 版本 | 日期 | 修改人 | 说明 |
|---|---|---|---|
| 0.1.0 | 2026-12-19 | 后端 | 建立环境手册文档结构骨架；实际环境值待 W3 回填 |

## 11. 参考

- [团队开发规范](./development-standards.md) 2.5、8.1–8.7、11.2、11.4
- [ADR-0001 本地优先架构](./adr/0001-local-first-desktop-architecture.md)、[ADR-0002 应用技术栈](./adr/0002-application-tech-stack.md)、[ADR-0003 本地推理栈](./adr/0003-local-inference-stack.md)
- [安全基线](./security.md) 3.6 SEC-API、3.7 SEC-MODEL、3.8 SEC-SUP
- 《AGS_PXDR 项目计划书 V1.0》1.4、7.4、8.2
