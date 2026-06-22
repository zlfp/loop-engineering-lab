---
id: LAB-M06-01-codex
module: M06
tool: codex
type: lab
status: todo
updated: 2026-06-16
source_refs: [SRC-0120, SRC-0121]
required_env: [已安装并登录的 Codex；GITHUB_PAT（或你所连 server 所需的密钥环境变量名）]
---

# LAB-M06-01-codex · 用 Codex 连一个 MCP server，让 agent 直接读外部数据（密钥走环境变量）

> 本 lab 自包含：只读本文件即可完成，**无需回翻任何学习 md**。这是 `LAB-M06-01`（Claude Code 版）的 **Codex 版**，独立可做。
> 🔒 红线：任何配置文件（尤其 `~/.codex/config.toml`）里**绝不**写明文 token/key，只用环境变量名引用。

## 目标（Why）
做完你能：(1) 在 `~/.codex/config.toml` 配一个 MCP server，让 Codex **直接读到外部系统的数据**（不再靠你复制粘贴）；(2) **用 `bearer_token_env_var` 把密钥放进环境变量**、配置里只写变量名，并**实测无明文密钥**；(3) 会用 Codex 的**审批策略** `default_tools_approval_mode` 与 `enabled_tools`/`disabled_tools` 给高风险工具加闸；(4) 体会"第三方 server = 能力 + 风险"的信任边界；(5)（可选）从 Codex 的 Plugins 目录装一个 plugin。

## 真实场景
你反复把 GitHub 上的 PR/issue 复制进对话让 Codex 处理。接上 MCP，Codex 直接读 GitHub、还能行动——你不再是 loop 的复制粘贴瓶颈。

## 内联上下文（做本练习需要知道的最小知识）
- **MCP（Model Context Protocol）= 连真实工具的开源标准**。连上后 Codex **双向**操作外部系统：不仅读取，还能行动。CC 与 Codex 用同一标准，**同一个 server 两边常通用**，差别只在配置格式。
- **Codex 配置 MCP**：写在 `~/.codex/config.toml`（或项目级 `.codex/config.toml`）的 `[mcp_servers.<name>]` 表。两类 transport：
  - **STDIO（本地进程）**：`command`（必需）+ 可选 `args` / `env` / `cwd`。
  - **HTTP（远程）**：`url`（必需）+ 可选 `bearer_token_env_var` / `http_headers`。
  ```toml
  # 远程 HTTP 例（GitHub MCP，密钥走环境变量名，不写明文）
  [mcp_servers.github]
  url = "https://api.githubcopilot.com/mcp/"
  bearer_token_env_var = "GITHUB_PAT"
  ```
- **CLI / 命令**：`codex mcp add <name>`（`--env VAR=VALUE`，主要用于 stdio）、`codex mcp login <name>`（OAuth 流程）、`codex mcp --help`（更多操作）；TUI 里 `/mcp` 看状态。
- **密钥红线**：HTTP 用 `bearer_token_env_var = "GITHUB_PAT"`**指向环境变量名**；STDIO 用 `env_vars`。**配置文件里只写变量名，真值放环境变量，绝不提交明文。**
- **审批 / 工具过滤**：Codex 把工具置于审批策略下——`default_tools_approval_mode` 取值 `auto` / `prompt` / `approve`，可对单个工具覆盖；用 `enabled_tools` / `disabled_tools` 过滤。给"会写"的高风险工具设 `prompt`/`approve`，是给能力加闸的关键手段。
- **信任边界**：MCP server 常是第三方代码、会 fetch 外部内容 → **prompt injection + 供应链风险**。连前先确认你信任它。
- **plugin（可选段用）**：Codex plugin 可含 **Skills**（可复用指令）/ **Apps**（连 GitHub/Slack/Google Drive）/ **MCP servers**。从 app 的 **Plugins 目录**或 CLI `/plugins` 安装；用 `@` 显式选某 skill；`config.toml` 里设 `enabled = false` 可禁用而不卸载。

## 前置与检查命令
```bash
codex --version
git --version
# 把 PAT 放进环境变量（只检查是否已设置，别打印值）：
echo "${GITHUB_PAT:+GITHUB_PAT is set}"
```
- 拿一个 GitHub fine-grained PAT，`export GITHUB_PAT=...` 放进环境变量。
- **不想用外部账号？** 把 T2 换成任一**本地 stdio server**：在 `[mcp_servers.<name>]` 里写 `command`/`args`/`env`（具体启动命令以该 server 官方文档为准），T4/T5/T6 同样可做。

## 工作目录
一个测试 git 仓：`~/loop-lab/M06-01-codex/`。
```bash
mkdir -p ~/loop-lab/M06-01-codex && cd ~/loop-lab/M06-01-codex && git init
```

## 任务清单（勾选即断点）
- [ ] **T1 准备**：`git init` 测试仓；确认 `export GITHUB_PAT=...` 已设置（`echo "${GITHUB_PAT:+set}"`）。
- [ ] **T2 配一个 MCP server**：编辑 `~/.codex/config.toml`，加上面内联里的 `[mcp_servers.github]` 块（`url` + `bearer_token_env_var = "GITHUB_PAT"`）。若该 server 走 OAuth，则改用 `codex mcp login github` 完成授权。
- [ ] **T3 验证连接**：启动 Codex，在 TUI 里 `/mcp` 确认 `github` 已连、工具数 > 0。把输出存 `evidence-connect.txt`。
- [ ] **T4 让 Codex 真读外部数据**：发一句需要该 server 的请求，例如：
  > "用 github MCP 列出 <你的某个仓库> 里 open 的 PR" 或 "读 issue #1 并总结"。
  确认 Codex **调用了该 server 的工具并返回真实数据**（不是它编的）。把结果存 `evidence-read.txt`。
- [ ] **T5 密钥红线（核心）**：确认 `~/.codex/config.toml` 里是 `bearer_token_env_var = "GITHUB_PAT"`（**变量名**），不是明文 token：
  ```bash
  grep -i "ghp_\|github_pat *=\|bearer [A-Za-z0-9]" ~/.codex/config.toml   # 预期：搜不到明文 token ✅
  ```
  （`bearer_token_env_var = "GITHUB_PAT"` 是变量名，不算明文，可保留。）把结果存 `evidence-secret.txt`。
- [ ] **T6 给能力加闸（审批 / 过滤）**：在 `config.toml` 里设 `default_tools_approval_mode = "prompt"`（或对会写的高风险工具单独设 `approve`），并用 `disabled_tools` 关掉你不需要的工具。重启 Codex，触发一次需审批的调用，观察它**先问你再执行**。把观察存 `evidence-approval.txt`。
- [ ] **T7（可选 · 装一个 plugin）**：从 Codex app 的 **Plugins 目录**（或 `/plugins`）装一个 plugin，用 `@` 显式调用它的某个 skill；再到 `config.toml` 把它设 `enabled = false` 验证"禁用但不卸载"。
- [ ] **T8（可选 · CC 跨工具体感）**：在一个项目里用 CC 的 `claude mcp add --transport http github https://api.githubcopilot.com/mcp/ --header "Authorization: Bearer ${GITHUB_PAT}"` 配同一个 server，体会"同一个 MCP server、两种配置格式（Codex toml vs CC `.mcp.json`/CLI）"。

## 验收 · 出师标准（可自检）
- [ ] `/mcp` 显示 server **已连接且工具数 > 0**（`evidence-connect.txt`）。
- [ ] `evidence-read.txt` 能看出 Codex **调用了该 server 的工具读到真实外部数据**。
- [ ] `evidence-secret.txt`：`grep` 在 `config.toml` 里**搜不到明文 token**，密钥以 `bearer_token_env_var` 指向环境变量名。
- [ ] 你能口头说清：Codex 用什么文件/字段配 MCP、`default_tools_approval_mode` 三个取值各是什么、第三方 server 的两类风险、你怎么给"会写"的工具加闸。
> 全部打勾 = 通过 LAB-M06-01-codex。回 `进度.md` 的「Codex 伴随 lab 进度」标记完成（按 `START-HERE.md` 写回顺序）。

## 踩坑回填（遇到就记：现象 / 原因 / 解决）
-（留空）

## 主动回忆关卡（合上本文件答）
1. Codex 用哪个文件、哪个表配 MCP server？HTTP 与 STDIO 各需哪些字段？
2. 密钥怎么放才不泄露？`bearer_token_env_var` 里写的是变量名还是真值？
3. `default_tools_approval_mode` 的三个取值分别意味着什么？你会给"能写/能删"的工具设哪个、为什么？

## 延伸阅读（非完成本 lab 所必需）
- SRC-0120 MCP（Codex）https://developers.openai.com/codex/mcp
- SRC-0121 Plugins（Codex）https://developers.openai.com/codex/plugins
- SRC-0220 Connect Claude Code to tools via MCP（CC，对比）https://code.claude.com/docs/en/mcp.md
