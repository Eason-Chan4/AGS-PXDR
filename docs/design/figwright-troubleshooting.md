# figwright 排障

| 项目 | 内容 |
|---|---|
| 文档编号 | AGS-PXDR-DESIGN-005 |
| 版本 | 1.0.0 |
| 状态 | 首版（随 UI v1.0） |
| 更新日期 | 2026-12-20 |
| 适用范围 | figwright MCP 服务器 + Figma 插件在本项目的配置、连接、读写边界与排障 |
| 维护 / Owner | UI 设计师（@crownmoch） |
| 依据 | `docs/development-standards.md` §3.6、§10.5；ADR-0006；UI v1.0 的 Figma 文件结构 |
| 关联文档 | [设计系统入口](./README.md)、[组件映射](./component-map.md)、[图标映射](./icon-map.md) |

## 摘要

figwright 是本地 MCP 服务器 + Figma 插件的桥接工具，用于让 Agent 读取设计上下文（布局、字体、变量、组件），并在授权范围内写入草稿。**它不替代设计评审，不进入 CI**。默认只读；本项目的 `05 Handoff/Drafts` 页面尚未建立，因此当前**不开放任何 figwright 写入**，Agent 只能读取。

## 1. 环境要求

| 组件 | 要求 |
|---|---|
| Node.js | 22.12+（项目统一 Node 22 LTS） |
| Figma | 桌面端（插件导入与运行需要；免费版即可） |
| figwright 插件 | 从官方最新 Release 获取 `manifest.json` 与 `dist`，在 Figma 桌面端 `Plugins → Development → Import plugin from manifest…` 导入 |
| MCP 客户端 | Claude Code 等项目级 `.mcp.json` 配置见下 |

```json
{
  "mcpServers": {
    "figwright": {
      "command": "npx",
      "args": ["-y", "@figwright/mcp@latest"]
    }
  }
}
```

- `.mcp.json` 只包含命令与版本，不含密钥、令牌、个人路径。
- 统一使用 `@figwright/mcp@latest`；版本更新由项目经理统一通告。收到通告后重启 MCP 服务器、更新 Figma 插件，并在 Figma 插件 Debug 页确认服务器与插件版本一致。
- 已打开的会话不会自动获得新版本工具；未收到通告时无需主动升级。

## 2. 连接步骤

1. 打开 Figma 桌面端并打开设计文件。
2. 运行 Figwright 插件，确认显示 **Connected**。
3. 启动/重启 MCP 服务器；让 Agent 执行 `ping` 确认。
4. 使用 `list_files` / `use_file` 明确当前文件；一个 Agent 一次只操作一个文件。
5. 操作期间保持 Figma 桌面端打开并尽量置于前台。

## 3. 读写边界

| 操作 | 允许范围 | 要求 |
|---|---|---|
| 读取 | 全部设计稿 | 默认只读；`get_design_context`、`token_map`、`component_map`、`icon_map`、`design_diff`、截图/导出 |
| 写入草稿 | `05 Handoff/Drafts` 或设计师指定的草稿页 | 需设计师事先同意；复制页面后操作；不得覆盖源 Frame |
| 写入源稿 | `03 Screens`、`02 Components`、`01 Foundations` | **禁止**；仅设计师本人可改，或设计师明确书面授权 |
| 删除/发布 | 任何 Figma 节点/库 | **禁止**；由设计师人工操作 |

**本项目当前限制**：UI v1.0 尚未建立 `05 Handoff/Drafts` 页面（当前为 10 个业务模块页 + `设计系统/组件与令牌` 页），所以 **figwright 写入一律不允许**；读取时也不得修改源 Frame、重命名 Frame 或批量替换样式。建立 `05 Handoff/Drafts` 后按上表开放草稿写入。

## 4. 常见问题

| 现象 | 优先检查 | 处理 |
|---|---|---|
| `ping` 失败/连接超时 | Figma 桌面端是否打开；插件是否运行并显示 Connected；MCP 服务器是否重启；Figma 是否在前台 | 依次检查并重试；仍失败则重启插件 + MCP，确认 Node 版本 ≥22.12 |
| 工具版本不匹配 | 服务器与插件版本是否一致；更新后是否重连 | 按项目经理通告统一更新；重启 MCP/插件并确认版本一致 |
| 读到错误文件 | 是否执行 `use_file`；是否有多个 Figma 文件打开 | 执行 `list_files`，用 `use_file` 明确目标文件；一次只开一个文件 |
| 写入被拒绝/超时 | 是否在允许的草稿页；是否与设计师并发编辑；文件是否过大 | 停止写入；由设计师在 Figma 检查当前页与编辑状态；只读操作改为导出/截图 |
| 插件不在菜单中 | 是否已通过 `Import plugin from manifest…` 导入；Figma 是否为桌面端 | 重新导入 manifest；确认不是浏览器端受限环境 |
| 工具读取不到令牌/组件 | 本项目采用单文件 + 文档规范，不建 Figma Team library/组件库；UI v1.0 当前为 SVG 导入稿 | 以 [design-tokens.md](./design-tokens.md)、[component-map.md](./component-map.md) 为准；组件/色板在设计文件内直接查看，不要求额外 Team library |
| 读取到“虚线弧/圆环不对” | Figma 对 `stroke-dasharray` 圆形弧的导入与浏览器不同（会把弧拆成多段） | 该问题已通过改用显式 SVG `path` 圆弧修复；设计要求见 [component-map.md](./component-map.md) §5 |

## 5. 版本与故障记录

- 故障处理记录写入 PR/issue，注明：时间、Figma 文件/Frame、figwright 服务器与插件版本、现象、处理、结果。
- 版本更新由项目经理统一通告；成员不得自行升级到未通告版本。
- 涉及权限、机密或患者数据的问题按 `docs/security/incident-response.md` 处理；禁止在 issue/PR 中贴真实数据。
- figwright 不进入 CI；CI 视觉回归使用仓库基线，不依赖 Figma 桌面端/插件。

## 6. 变更记录

| 版本 | 日期 | 变更 | 作者 |
|---|---|---|---|
| 1.0.0 | 2026-12-20 | 首版：整理环境、连接、读写边界、常见问题与项目限制 | UI 设计师 |
