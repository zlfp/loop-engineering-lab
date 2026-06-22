---
id: M06
title: Plugins & Connectors（MCP）
type: module
status: doing
updated: 2026-06-16
source_refs: [SRC-0120, SRC-0220, SRC-0121, SRC-0222, SRC-0221, SRC-0122, SRC-0224, SRC-0223]
---

# M06 · Plugins & Connectors（MCP）

## 一句话结论

**MCP 是把你的 loop 接到真实世界的标准插座——让 agent 直接读写 issue tracker / 数据库 / Slack / Figma / 监控，而不是靠你复制粘贴；plugin 则是把"连接器 + skill + agent + hook"打包成一键安装的分发单元。** 一句话记住三者关系：**skill 是创作格式，plugin 是分发方式，MCP 是连真实工具的协议**。CC 与 Codex 用的是**同一个开放标准 MCP**，所以连接器常常两边通用。（SRC-0220, SRC-0120, SRC-0222）

---

## 一、为什么重要：没接真实工具的 loop，只是在文件系统里空转

到这里你的 loop 已经有记忆（M02）、会固化知识（skill, M03）、能分工校验（subagent, M04）、能并行隔离（worktree, M05）。但它还**够不到你工作真正发生的地方**：bug 在 Jira、报错在 Sentry、数据在 PostgreSQL、设计稿在 Figma、对话在 Slack。只要这些还要你手动复制粘贴进对话，loop 就在你这个人肉接口上断流。（SRC-0220）

**MCP（Model Context Protocol）是一个开源标准**，给 agent 一个统一的方式去连接外部工具、数据库、API。连上之后 agent 直接读取并在那些系统里**采取行动**——"实现 ENG-4521 这个 issue 并开 PR"、"查最近 24h 最常见的错误"、"按 Slack 里新贴的 Figma 设计更新邮件模板"都能一句话发起。（SRC-0220）

**plugin 解决的是另一个问题：复利分发。** 你辛苦配好的一套 connector + skill + 审查 agent + 提交前 hook，怎么让队友一键拥有、还能版本化更新？答案就是打成一个 plugin，从 marketplace 安装。**skill/connector 是你写的"能力"，plugin 是把它们装箱寄出去的"集装箱"。**（SRC-0222, SRC-0121）

---

## 二、核心心智模型

### 1）MCP 把 loop 从"本地文件系统"接到"真实外部系统"
```mermaid
flowchart LR
    subgraph LOOP["你的 loop（agent）"]
        A["agent"]
    end
    A <-->|MCP| ISS["issue tracker<br/>(Jira/GitHub)"]
    A <-->|MCP| DB["数据库<br/>(PostgreSQL)"]
    A <-->|MCP| MON["监控<br/>(Sentry)"]
    A <-->|MCP| DSN["设计<br/>(Figma)"]
    A <-->|MCP| CHAT["协作<br/>(Slack/Gmail)"]
```
没有 MCP 时，这些系统的信息全靠你**复制进对话**——你就是 loop 的瓶颈接口。接上 MCP，agent 直接读和写。（SRC-0220）

### 2）三层关系：skill（创作）→ plugin（打包分发）→ MCP（连真实工具）
```mermaid
flowchart TB
    subgraph PLUGIN["plugin = 集装箱（一键安装 + 版本化 + 团队一致）"]
        SK["skills/（固化的工作流, M03）"]
        AG["agents/（专职子代理, M04）"]
        HK["hooks/（生命周期注入, M08）"]
        MCP["MCP servers（连真实工具的连接器）"]
    end
    PLUGIN -->|从 marketplace 安装| TEAM["你 + 队友都拥有同一套能力"]
```
- **MCP server / connector**：连一个真实外部系统的"插头"。
- **plugin**：把若干 skill + agent + hook + MCP server **捆一起**分发；装一个 plugin = 同时拿到里面所有能力。
- **判据**：自己一个项目用 → 直接放 `.claude/`（CC）/ `.codex/`（Codex）；要分享给队友/社区、要版本化 → 打成 plugin。（SRC-0222）

### 3）信任边界：MCP server 是第三方代码，会 fetch 外部内容
MCP server 往往是**别人写的、会去拉外部内容**的进程。这两点叠加 = **prompt injection 风险**（外部内容里藏指令骗你的 agent）+ **供应链风险**（你跑了不可信代码）。所以"连之前先确认你信任这个 server"是硬规矩；CC 对项目级 `.mcp.json` 的 server **默认要你批准后才用**。（SRC-0220）

> 这把 M06 和 M10（风险）连起来：**接真实工具 = 给 loop 装上手脚，也 = 给它打开一扇可被利用的门。** 能力越大，信任边界越要画清。

---

## 三、Claude Code 怎么做（SRC-0220, SRC-0222）

### 连 MCP（connector）
- **加 server**（三种 transport）：
  ```bash
  claude mcp add --transport http <name> <url>          # 远程 HTTP（推荐）
  claude mcp add --transport sse  <name> <url>          # SSE（已废弃，尽量用 http）
  claude mcp add <name> -- <command> [args...]          # 本地 stdio，-- 后是启动 server 的命令
  ```
  - `--env KEY=value` 传环境变量、`--header "Authorization: Bearer ..."` 传认证头、`--scope` 选作用域。
- **管理**：`claude mcp list` / `claude mcp get <name>` / `claude mcp remove <name>`；会话内 `/mcp` 看状态、跑 OAuth 登录。
- **三个作用域（决定"在哪些项目加载 + 要不要进版本库"）**：
  | scope | 加载范围 | 团队共享 | 存哪 |
  |---|---|---|---|
  | `local`（默认） | 仅当前项目 | 否 | `~/.claude.json` |
  | `project` | 仅当前项目 | **是（随 `.mcp.json` 进版本库）** | 项目根 `.mcp.json` |
  | `user` | 你所有项目 | 否 | `~/.claude.json` |
  优先级：local > project > user > plugin > claude.ai connector。
- **认证 & 密钥红线**：远程 server 走 **OAuth 2.0**（`/mcp` 里完成浏览器登录，token 安全存储自动刷新）。`.mcp.json` 支持 **`${VAR}` / `${VAR:-default}` 环境变量展开**——团队共享配置时**用变量引用密钥，绝不把 token 明文写进 `.mcp.json` 提交**。
- **工具如何暴露给 agent**：MCP 工具以 **`mcp__<server>__<tool>`** 命名；MCP prompt 变成命令 `/mcp__<server>__<prompt>`；MCP resource 用 `@<server>:protocol://path` 引用。
- CC 自身也能当 server：`claude mcp serve`。

### 做 plugin（打包分发）
- **manifest**：plugin 根目录下 `.claude-plugin/plugin.json`（`name` / `description` / `version` / `author`）。⚠️ **只有 `plugin.json` 放进 `.claude-plugin/`**，其余目录都在 plugin 根。
- **结构**（按需取用）：`skills/<name>/SKILL.md`、`agents/`、`hooks/hooks.json`、**`.mcp.json`（捆 MCP server）**、`commands/`、`.lsp.json`、`monitors/`。
- **本地开发/测试**：`claude --plugin-dir ./my-plugin` 直接加载；改完 `/reload-plugins` 热更；`claude plugin init <name>` 脚手架。
- **分发/安装**：`/plugin marketplace add <repo>` 加市场 → `/plugin install <name>@<marketplace>` 装；`claude plugin validate` 提交前校验。官方市场 `claude-plugins-official`（精选）/ `claude-community`（社区）。
- **standalone vs plugin**：单项目自用 → `.claude/`（短名 `/hello`）；分享/版本化 → plugin（带命名空间 `/plugin-name:hello`，避免重名冲突）。

## 四、Codex 怎么做（SRC-0120, SRC-0121）

### 连 MCP（connector）
- **配置**：`~/.codex/config.toml`（或项目级 `.codex/config.toml`）里的 **`[mcp_servers.<name>]`** 表。
- **CLI**：`codex mcp add <name>`（`--env VAR=VALUE`）、`codex mcp login <name>`（OAuth 流程）、TUI 里 `/mcp`。
- **transport**：**STDIO**（`command` + 可选 `args`/`env`/`cwd`）/ **HTTP**（`url` + 可选 `bearer_token_env_var`/`http_headers`）。
- **认证 & 密钥**：HTTP 用 `bearer_token_env_var` 指向环境变量名；STDIO 用 `env_vars`（`source = "local"/"remote"`）；OAuth 走 `codex mcp login`。**同样：密钥放环境变量，不写进配置明文。**
- **审批 / 工具过滤**：Codex 把 MCP 的 `instructions` 当 server 级指引；工具受审批策略约束 **`default_tools_approval_mode`**（`auto` / `prompt` / `approve`）+ 单工具覆盖；可用 `enabled_tools` / `disabled_tools` 过滤。

### 做 plugin（打包分发）
- **plugin 含三类**：**Skills**（可复用指令）、**Apps**（连 GitHub / Slack / Google Drive 等真实工具）、**MCP servers**。装上 plugin，里面的 skill 立即可用。
- **安装**：Codex app 的 **Plugins 目录**，或 CLI **`/plugins`**。目录分三区：**Curated by OpenAI / Shared with you / Created by you**。
- **调用**：自然语言描述任务自动触发，或打 **`@`** 显式选某个 plugin / skill。
- **分发**：通过 **marketplace source**（如给项目/团队的 repo marketplace）发布共享。
- **开关**：`~/.codex/config.toml` 里把某 plugin 设 `enabled = false` 可禁用而不卸载。

## 五、双工具对照表

| 维度 | Claude Code | Codex |
|---|---|---|
| 连 MCP 命令 | `claude mcp add --transport http/sse <name> <url>` / `... <name> -- <cmd>`（stdio） | `codex mcp add <name>` / 写 `config.toml` |
| MCP 配置文件 | `.mcp.json`（项目）/ `~/.claude.json`（local/user） | `~/.codex/config.toml` 的 `[mcp_servers.<name>]` |
| transport | http / sse(废弃) / stdio / ws | STDIO / HTTP |
| 作用域 | `--scope local/project/user`（project 进版本库共享） | 用户级 `~/.codex/` / 项目级 `.codex/` |
| 认证 | OAuth（`/mcp`）/ header / `${VAR}` 展开 | `codex mcp login` / `bearer_token_env_var` / env |
| 工具暴露 | `mcp__server__tool`、`/mcp` 查状态 | 审批模式 `default_tools_approval_mode` + `enabled/disabled_tools` |
| plugin 装什么 | skills/agents/hooks/`.mcp.json`/commands/lsp/monitors | Skills / Apps / MCP servers |
| plugin manifest | `.claude-plugin/plugin.json` | （app/CLI 管理，`config.toml` 开关） |
| 安装/分发 | `/plugin marketplace add` + `/plugin install x@market`；`--plugin-dir` 本地测 | Plugins 目录 / `/plugins`；marketplace source |
| 显式调用 plugin 能力 | `/plugin-name:skill` | `@` 选 plugin/skill |

> 共同形状：**用同一个开放标准 MCP 连真实工具（密钥走环境变量、连前先信任）；把 skill+agent+hook+connector 打成 plugin 一键分发。** 差别在配置格式（CC 的 `.mcp.json`/`plugin.json` vs Codex 的 `config.toml`）和调用语法。因为协议同标准，**很多 connector 两边通用**。

---

## 六、实操建议

1. **发现"又在复制粘贴"就该接 MCP**：你反复把 issue / 日志 / 监控数据贴进对话时，就是该连那个系统的 server 了。（SRC-0220）
2. **密钥永远走环境变量，绝不写进会提交的配置**：CC 用 `${VAR}` 展开、Codex 用 `bearer_token_env_var`；`.mcp.json`/`config.toml` 里只放变量名。（红线，呼应 `START-HERE.md` §五）
3. **团队共享用 project scope**：CC 把 server 加到 `.mcp.json`（`--scope project`）进版本库，队友 clone 即得（用前会要他们批准）。（SRC-0220）
4. **连前先确认信任这个 server**：第三方 + 会 fetch 外部内容 = prompt injection + 供应链风险。优先用目录里审核过的连接器。（SRC-0220）
5. **自用先 standalone，要分享再打 plugin**：先在 `.claude/` / `.codex/` 里快速迭代，成熟了再 `claude plugin init` 打包、走 marketplace 分发。（SRC-0222）
6. **plugin 是"原语集装箱"**：它把 M03 skill / M04 agent / M08 hook / 本模块 connector 装在一起——一个好 plugin 往往是你整条 loop 的可复用切片。
7. **善用 MCP resource / prompt**：`@server:...` 引资源、`/mcp__server__prompt` 跑服务端预置 prompt，比让 agent 自己摸索更稳。（SRC-0220）

---

## 七、常见误解

- **误解："MCP 就是给 agent 多几个工具按钮。"** 不止。它是**双向**的——agent 不仅读取，还能在外部系统**采取行动**（开 PR、建 issue、发草稿）。能力边界因此要配信任边界。（SRC-0220）
- **误解："skill 和 plugin 是一回事。"** 错。**skill 是创作格式（写能力），plugin 是分发方式（装箱寄出）**；plugin 里可以装 skill，也可以装 agent/hook/MCP server。（SRC-0222, SRC-0121）
- **误解："把 token 写进 `.mcp.json` 提交方便团队共享。"** 危险。要用环境变量展开（`${VAR}`）；明文密钥进版本库 = 泄露。（SRC-0220）
- **误解："连上的 MCP server 都是安全的。"** 错。第三方 server + 会拉外部内容 = prompt injection + 供应链风险；连前先确认信任，CC 还要你批准项目级 server。（SRC-0220）
- **误解："CC 和 Codex 的连接器要各写一套。"** 大多不用。MCP 是开放标准，同一个 server 两边常能复用，差别只在配置文件格式。（SRC-0120, SRC-0220）

---

## 八、主动回忆关卡（合上文档，用自己的话答）

1. 一句话说清 skill / plugin / MCP 三者的分工。哪个是"创作"、哪个是"分发"、哪个是"连真实工具的协议"？
2. 你要把一台数据库接进 loop，密钥该放哪、绝不能放哪？CC 和 Codex 各用什么机制引用密钥？
3. 团队要共享同一套 MCP server，CC 用哪个 scope、存在哪个文件、为什么队友用前会被要求批准？
4. 为什么"连一个第三方 MCP server"同时是能力增益和风险敞口？至少说两类风险。
5. 场景应用：你想做一个能被全组一键安装的"PR 审查能力"——它要连 GitHub（读 PR）、带一个对抗式审查 subagent、并在提交前自动跑 lint。你会把哪些东西打进一个 plugin？MCP server 怎么连、密钥怎么处理？用 CC 还是 Codex 说清落地路径。（答到 2 分以上算过理解关）

> 评分：0=答不出 / 1=要翻原文 / 2=能独立解释 / 3=能独立应用并讲失败模式。

## 九、出师标准（能力，不是"读完了"）
- [ ] 能讲清 **skill（创作）/ plugin（分发）/ MCP（连真实工具的协议）** 三者关系，以及"自用 standalone vs 分享打 plugin"的判据。
- [ ] 能在 CC（`claude mcp add` + `.mcp.json`）或 Codex（`config.toml` 的 `[mcp_servers]` + `codex mcp add`）里连一个 MCP server，**密钥走环境变量**，并说清 scope/审批/信任边界。
- [ ] 完成 `LAB-M06-01`（CC 版）或 `LAB-M06-01-codex`（Codex 版）：连一个真实/本地 MCP server 让 agent 直接读到外部数据，并把密钥正确地放在环境变量里。

## 十、关联 lab
- `LAB-M06-01`（CC 版，见 `模块/060-plugins-mcp-lab.md`）
- `LAB-M06-01-codex`（Codex 版，见 `模块/060-plugins-mcp-lab-codex.md`）

---

## 本模块依据来源
- SRC-0220 — Connect Claude Code to tools via MCP（CC）https://code.claude.com/docs/en/mcp.md
- SRC-0120 — MCP（Codex）https://developers.openai.com/codex/mcp
- SRC-0222 — Create plugins（CC）https://code.claude.com/docs/en/plugins.md
- SRC-0121 — Plugins（Codex）https://developers.openai.com/codex/plugins
- 其余按需：SRC-0221 — MCP quickstart（CC）· SRC-0122 — Build plugins（Codex）· SRC-0224 — Plugin marketplaces（CC）· SRC-0223 — Plugins reference（CC）
