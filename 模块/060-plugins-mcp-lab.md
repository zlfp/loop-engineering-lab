---
id: LAB-M06-01
module: M06
tool: claude-code
type: lab
status: todo
updated: 2026-06-16
source_refs: [SRC-0220, SRC-0222]
required_env: [已安装并登录的 Claude Code；GITHUB_PAT（或你所连 server 所需的密钥环境变量名）]
---

# LAB-M06-01 · 用 Claude Code 连一个 MCP server，让 agent 直接读外部数据（密钥走环境变量）

> 本 lab 自包含：只读本文件即可完成，**无需回翻任何学习 md**。
> 🔒 红线：任何会提交的文件（尤其 `.mcp.json`）里**绝不**写明文 token/key，只用环境变量引用。

## 目标（Why）
做完你能：(1) 用 `claude mcp add` 连一个 MCP server，让 agent **直接读到外部系统的数据**（不再靠你复制粘贴）；(2) **把密钥正确放进环境变量**、在 `.mcp.json` 里用 `${VAR}` 引用，并**实测配置文件里没有明文密钥**；(3) 说清 `local/project/user` 三个 scope 哪个进版本库、为什么项目级 server 用前要批准；(4) 体会"第三方 server = 能力 + 风险"的信任边界；(5)（可选）把能力打成一个最小 plugin。

## 真实场景
你反复把 GitHub 上的 PR/issue 复制进对话让 agent 处理。接上 MCP，agent 直接读 GitHub、还能开 issue/PR——你不再是 loop 的复制粘贴瓶颈。

## 内联上下文（做本练习需要知道的最小知识）
- **MCP（Model Context Protocol）= 连真实工具的开源标准**。连上后 agent **双向**操作外部系统：不仅读取，还能行动（开 PR、建 issue）。
- **`claude mcp add` 三种 transport（真语法）**：
  ```bash
  claude mcp add --transport http <name> <url>          # 远程 HTTP（推荐）
  claude mcp add --transport sse  <name> <url>          # SSE（已废弃）
  claude mcp add <name> -- <command> [args...]          # 本地 stdio：-- 之后是启动 server 的命令
  ```
  附加选项：`--env KEY=value`（传环境变量）、`--header "Authorization: Bearer ..."`（认证头）、`--scope local|project|user`。
- **管理命令**：`claude mcp list` / `claude mcp get <name>` / `claude mcp remove <name>`；会话内 `/mcp` 看连接状态、工具数，并完成 OAuth 登录。
- **三个 scope**（决定加载范围 + 是否共享）：
  | scope | 加载范围 | 团队共享 | 存哪 |
  |---|---|---|---|
  | `local`（默认） | 仅当前项目 | 否 | `~/.claude.json` |
  | `project` | 仅当前项目 | **是（随 `.mcp.json` 进版本库）** | 项目根 `.mcp.json` |
  | `user` | 你所有项目 | 否 | `~/.claude.json` |
  项目级 `.mcp.json` 的 server，CC **默认要你批准后才用**（重置批准：`claude mcp reset-project-choices`）。
- **密钥红线**：`.mcp.json` 支持 `${VAR}` / `${VAR:-default}` 环境变量展开。**密钥放环境变量，配置文件里只写 `${VAR}`，绝不提交明文 token。**
- **工具如何出现**：MCP 工具以 `mcp__<server>__<tool>` 命名；resource 用 `@<server>:protocol://path` 引用。
- **信任边界**：MCP server 常是第三方代码、会 fetch 外部内容 → **prompt injection + 供应链风险**。连前先确认你信任它，优先用 [Anthropic Directory](https://claude.ai/directory) 里审核过的连接器。
- **最小 plugin（可选段用）**：plugin 根放 `.claude-plugin/plugin.json`（`name`/`description`/`version`），能力放 `skills/<name>/SKILL.md`；`claude --plugin-dir ./p` 本地加载，`/p:skillname` 调用。

## 前置与检查命令
```bash
claude --version
git --version
# 主线用 GitHub server 时，把 PAT 放进环境变量（只检查是否已设置，别打印值）：
echo "${GITHUB_PAT:+GITHUB_PAT is set}"
```
- 拿一个 GitHub fine-grained PAT（[github.com/settings/personal-access-tokens](https://github.com/settings/personal-access-tokens)），`export GITHUB_PAT=...` 放进环境变量。
- **不想用外部账号？** 把 T2 换成任一**本地 stdio server**：`claude mcp add <name> -- <该 server 的启动命令>`（语法同上，具体启动命令以该 server 官方文档为准），T4/T5/T6 同样可做。

## 工作目录
一个测试 git 仓：`~/loop-lab/M06-01/`（用来演示 project scope 的 `.mcp.json` 进版本库）。
```bash
mkdir -p ~/loop-lab/M06-01 && cd ~/loop-lab/M06-01 && git init
```

## 任务清单（勾选即断点）
- [ ] **T1 准备测试仓**：在 `~/loop-lab/M06-01/` `git init`。确认 `export GITHUB_PAT=...` 已设置（`echo "${GITHUB_PAT:+set}"`）。
- [ ] **T2 连一个 MCP server**（主线 GitHub 远程 HTTP，命令来自官方文档）：
  ```bash
  claude mcp add --transport http github https://api.githubcopilot.com/mcp/ \
    --header "Authorization: Bearer ${GITHUB_PAT}"
  ```
  （备选本地 stdio：`claude mcp add <name> -- <启动命令>`。）
- [ ] **T3 验证连接**：`claude mcp list` 看到 `github`；`claude mcp get github` 看详情；进 `claude` 后 `/mcp` 看它已连、工具数 > 0（远程 server 若要 OAuth 就在 `/mcp` 里完成登录）。把输出存 `evidence-connect.txt`。
- [ ] **T4 让 agent 真读外部数据**：在 `claude` 里发一句需要该 server 的请求，例如：
  > "用 github MCP 列出 <你的某个仓库> 里 open 的 PR" 或 "读 issue #1 的内容并总结"。
  确认 agent **调用了 `mcp__github__*` 工具并返回真实数据**（不是它编的）。把对话/结果存 `evidence-read.txt`。
- [ ] **T5 密钥红线（核心）**：把 server 写成用 `${VAR}` 引用密钥而非明文。用 `--scope project` 重加，让它落到 `.mcp.json`：
  ```bash
  claude mcp remove github
  claude mcp add --transport http github https://api.githubcopilot.com/mcp/ \
    --header "Authorization: Bearer ${GITHUB_PAT}" --scope project
  grep -i "ghp_\|github_pat\|bearer [A-Za-z0-9]" .mcp.json    # 预期：搜不到明文 token ✅
  cat .mcp.json                                                # 应看到 ${GITHUB_PAT} 这类变量引用，而非真值
  ```
  把"grep 搜不到明文 token"的结果存 `evidence-secret.txt`。
- [ ] **T6 scope 与批准**：确认 `.mcp.json` 出现在 `git status`（project scope = 进版本库共享）。用一句话写进 `evidence-scope.txt`：为什么队友 clone 后**用前会被要求批准**这个 server（提示：`.mcp.json` 来自他人 = 不可全信），以及 `claude mcp reset-project-choices` 干嘛。
- [ ] **T7（可选 · 打个最小 plugin）**：建 `myplugin/.claude-plugin/plugin.json`（`name: "myplugin"`）+ `myplugin/skills/hello/SKILL.md`（frontmatter 写 `description`）；`claude --plugin-dir ./myplugin` 加载，`/myplugin:hello` 调用，体会"skill 是创作、plugin 是分发"。
- [ ] **T8（可选 · Codex 跨工具体感）**：在 `~/.codex/config.toml` 的 `[mcp_servers.github]` 配同一个 server（HTTP url + `bearer_token_env_var` 指向环境变量名），体会"同一个 MCP server、两种配置格式"。

## 验收 · 出师标准（可自检）
- [ ] `/mcp`（或 `claude mcp get`）显示 server **已连接且工具数 > 0**（`evidence-connect.txt`）。
- [ ] `evidence-read.txt` 能看出 agent **调用了 `mcp__<server>__*` 工具读到真实外部数据**。
- [ ] `evidence-secret.txt`：`grep` 在 `.mcp.json` 里**搜不到明文 token**，密钥以 `${VAR}` 引用、真值在环境变量里。
- [ ] 你能口头说清：三个 scope 各自范围、哪个进版本库共享、为什么项目级 server 用前要批准、第三方 server 的两类风险。
> 全部打勾 = 通过 LAB-M06-01。回 `进度.md` 把 M06 的 `踩坑回填/出师通过` 更新（按 `START-HERE.md` 写回顺序）。

## 踩坑回填（遇到就记：现象 / 原因 / 解决）
-（留空）

## 主动回忆关卡（合上本文件答）
1. 你连的 server 用哪种 transport？密钥放在哪、配置文件里写的是什么（明文还是 `${VAR}`）？
2. 同样一个 server，加到 `local` 和 `project` scope 有什么不同？哪个会让队友也拿到？
3. 这个 server 第三方且会拉外部内容，可能带来哪两类风险？你做了什么来限制信任？

## 延伸阅读（非完成本 lab 所必需）
- SRC-0220 Connect Claude Code to tools via MCP https://code.claude.com/docs/en/mcp.md
- SRC-0222 Create plugins（CC）https://code.claude.com/docs/en/plugins.md
- SRC-0221 MCP quickstart（CC）https://code.claude.com/docs/en/mcp-quickstart.md
