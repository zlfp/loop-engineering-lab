---
id: M09
title: 无人化 / CI / 程序化（让 loop 真正自动跑）
type: module
status: doing
updated: 2026-06-16
source_refs: [SRC-0249, SRC-0245, SRC-0248, SRC-0205, SRC-0207, SRC-0208, SRC-0105, SRC-0104, SRC-0106]
---

# M09 · 无人化 / CI / 程序化（让 loop 真正自动跑）

## 一句话结论

**前八个模块都默认"你还坐在终端前"——你起会话、看它干、随时纠偏。M09 把 loop 推到你不在场也能运行的运行面：同一个 agent loop 被搬到离人越来越远的四个台阶上。** 这四个台阶不是四种新工具，而是**同一套 agent loop 的四种"投放方式"**：① **headless 程序化**（`claude -p` / `codex exec` 把一次 loop 变成可管道、可脚本的命令）；② **CI / GitHub Actions**（把 loop 钉在仓库事件上，跑在远端机器、你关机也继续）；③ **事件驱动 channels**（外部事件——CI webhook、Telegram 消息——推进一个**正在运行**的会话）；④ **Agent SDK 自建 loop**（不再用现成 CLI，用 `query()` / `Codex.run()` 在你自己的进程里编排同一套循环）。而驾驭这一切的前提，是先看懂 **agent loop 的内部机制**（SRC-0249：收 prompt → 评估/调工具 → 执行 → 重复 → 返回结果；一次"工具往返"= 一个 turn）——因为**无人化意味着没人临场踩刹车，你只能靠 turn/预算上限、权限模式、停机条件这三道"写死的安全带"把 loop 框住**。（SRC-0249, SRC-0245, SRC-0248）

---

## 一、为什么重要：把人移出回路后，"旋钮"就是唯一的安全带

到 M08 为止，你的 loop 已经有记忆、技能、分工、隔离、外部工具、自动心跳、生命周期硬约束。但它们全都假设了一个**隐含前提**：**你在场**。你能看着它跑、能在它跑偏时打断、能在它问权限时点"允许"。M09 要拆掉这个前提——让 loop 在**你睡着、你关机、你根本不知道它何时被触发**的情况下也能跑完。

这件事的价值很直接：

- **复利**：一个写好的 loop（"修这个 issue / 审这个 PR / 跑这套数据处理"）一旦能无人化运行，它就能在每个 PR、每次 push、每天凌晨自动复用，而不是每次都要你手动起一个会话。（SRC-0205）
- **规模**：人能同时盯的会话有限（这是 M05 的 orchestration tax）；无人化把"人盯着"这个瓶颈从关键路径上挪开。
- **嵌入**：loop 可以变成你工具链里的一个**普通命令**——`git diff | claude -p "当 typo linter"`、CI 里的一个 step、一个被 webhook 触发的服务。（SRC-0245, SRC-0248）

但代价也同样直接：**没人临场，就没人兜底**。交互式会话里你是最后一道防线；无人化会话里那道防线必须**提前写死成规则**。所以本模块真正的主题不是"有哪些跑法"，而是：

> **当你把人移出回路，agent loop 的那几个"旋钮"——能跑多少轮 / 花多少钱（turn & budget）、未授权动作怎么办（permission mode）、什么时候算干完（停机条件）——从"可选项"变成了"唯一的安全带"。** 看懂 loop 内部机制，就是为了知道这些旋钮各拧在哪。（SRC-0249）

---

## 二、核心心智模型

### 1）先看懂 agent loop 的内部机制（SRC-0249）——一切无人化的地基

不管是 `claude -p`、CI、还是 SDK，跑的都是**同一个循环**。它的一轮是这样的：（SRC-0249）

```mermaid
flowchart TB
    P["① 收到 prompt<br/>(+ system prompt / 工具定义 / 历史)"] --> EV["② 评估并响应<br/>输出 text 和/或 tool calls"]
    EV -->|"有 tool call"| EX["③ 执行工具<br/>(Bash/Edit/Read/MCP…，可被 hook 拦改)"]
    EX -->|"结果喂回"| EV
    EV -->|"无 tool call"| R["⑤ 返回结果<br/>ResultMessage: 最终文本 + token + cost + session_id"]
```

- **turn（轮）= 一次"工具往返"**：模型产出含 tool call 的输出 → 跑工具 → 结果喂回模型，这一圈是一个 turn。**turn 之间不交还控制权给你的代码**——它会一直自己转，直到某一轮模型产出**不含任何 tool call** 的纯文本，循环才结束。一个简单问题可能 1 个 turn，"重构 auth 模块并更新测试"可能链上几十个 turn。（SRC-0249）
- **loop 会吐出一串带类型的消息**，无人化时你就是靠解析它们来"隔空"知道 loop 在干嘛。五种核心类型：`SystemMessage`（`init` 是第一条带 session 元信息 / `compact_boundary` 在压缩后）、`AssistantMessage`（每轮模型响应）、`UserMessage`（每次工具执行结果回喂）、`StreamEvent`（开了流式才有的增量）、`ResultMessage`（**循环终点**，带最终文本 + token + cost + `session_id` + `subtype`）。（SRC-0249）
- **`ResultMessage.subtype` 是无人化的"体检报告"**：`success`（正常完成，**只有它带 `result` 文本**）/ `error_max_turns` / `error_max_budget_usd` / `error_during_execution`。脚本必须先看 subtype 再读结果——这是无人化里判断"它到底干完没"的唯一可靠依据。（SRC-0249）
- **上下文会累积、会自动压缩**：一个 session 内 context 不在 turn 之间重置，全部累加（system prompt + 工具定义 + 历史 + 工具输入输出）；逼近上限时 SDK 自动 **compaction**（摘要旧历史、发 `compact_boundary`）。**关键推论：早期 prompt 里的指令在压缩后可能丢失，持久规则要放 `CLAUDE.md`**（每轮重注入，呼应 M02）。（SRC-0249）

> 为什么这是地基：无人化最大的失败模式是"它跑飞了/跑空了你还不知道"。看懂 turn、消息流、subtype、compaction，你才能在没有人盯屏的情况下，给 loop 装上 turn 上限、读懂它的退出码、知道为什么规则要写进 CLAUDE.md 而不是开场 prompt。

### 2）无人化的四个台阶 = 同一个 loop，离人越来越远

```mermaid
flowchart LR
    A["你在终端<br/>交互式 claude / codex<br/>(M01–M08)"] --> B["① headless<br/>claude -p / codex exec<br/>一次 loop = 一条命令"]
    B --> C["② CI / GitHub Actions<br/>loop 钉在仓库事件上<br/>跑远端·关机也继续"]
    B --> D["③ 事件驱动 channels<br/>外部事件推进<br/>正在运行的会话"]
    B --> E["④ Agent SDK 自建 loop<br/>query() / Codex.run()<br/>在你的进程里编排"]
```

- **① headless 是其余三者的根**：CI 里跑的、SDK 包装的、channels 背后的，本质都是"非交互地起一次 loop"。先掌握 `claude -p` / `codex exec`，后面三个只是它的不同投放场。
- **② CI / GitHub Actions** 把 headless 调用钉在 GitHub 事件（PR、issue 评论、push、cron）上，跑在 GitHub 的 runner 上——**你电脑关了它照跑**。（SRC-0205）
- **③ channels** 是唯一"反方向"的台阶：不是你去起 loop，而是**外部事件被推进一个已经开着的会话**（CI 结果、聊天消息）。（SRC-0208）
- **④ Agent SDK** 是最彻底的一步：你不再用现成 CLI 的"形状"，而是用库（TS/Python）在自己的程序里调用同一套 agent loop，完全掌控工具、权限、预算、输出。GitHub Actions 本身就是建在 Agent SDK 之上的。（SRC-0248）

### 3）无人化的三道安全带（人不在，全靠它们）

| 安全带 | 它拦住什么 | CC 怎么拧 | Codex 怎么拧 |
|---|---|---|---|
| **轮次 / 预算上限** | loop 在开放式任务上**无限烧** | `--max-turns` / SDK `maxTurns`、`maxBudgetUsd`（命中返回 `error_max_turns`/`error_max_budget_usd`） | `codex exec` 配合脚本侧限制；SDK 控制 thread |
| **权限模式** | 未授权的危险动作**自动放行** | `--permission-mode`：`dontAsk`（锁死 CI）/`acceptEdits`/`bypassPermissions`（仅隔离环境）；`--allowedTools` 白名单 | `--sandbox`：默认 **read-only**，按需 `workspace-write` / `danger-full-access`（仅隔离 CI）；`safety-strategy` |
| **停机条件** | loop **不知道何时收手**（或提前收手） | 承接 M07 `/goal`、M08 Stop hook | 承接 M07 手搓判停、M08 command Stop hook |

> 三道安全带分别接 M09 自己（turn/budget）、M06 信任边界（权限/沙箱）、M07+M08（停机）。**交互式会话里这三样可以"先跑着，不行我打断"；无人化会话里它们必须在按下回车前就写死。** 这就是无人化区别于前八个模块的全部要害。（SRC-0249, SRC-0245, SRC-0105）

---

## 三、Claude Code 怎么做

### A. headless：`claude -p`（SRC-0245）

把 `-p`（或 `--print`）加到任何 `claude` 命令上，就进入非交互模式，所有 CLI flag 都能用：（SRC-0245）

```bash
claude -p "Find and fix the bug in auth.py" --allowedTools "Read,Edit,Bash"
```

要点（无人化高频）：

- **`--bare`：CI 的推荐姿势**。它**跳过**对 hooks / skills / plugins / MCP / auto memory / CLAUDE.md 的自动发现——保证"换台机器结果一样"，不会被队友 `~/.claude` 里的某个 hook 污染。需要什么就用 flag 显式传（`--append-system-prompt` / `--settings` / `--mcp-config` / `--agents` / `--plugin-dir`）。bare 模式认证只走 `ANTHROPIC_API_KEY`。官方说它**将来会变成 `-p` 的默认**。（SRC-0245）
- **管道化**：非交互模式读 stdin、写 stdout，像普通命令行工具一样接管道（stdin 上限 10MB，超了改用文件）：
  ```bash
  cat build-error.txt | claude -p '简述这个构建错误的根因' > output.txt
  ```
- **`--output-format`**：`text`（默认）/ `json`（带 `result` / `session_id` / `total_cost_usd` 等元信息）/ `stream-json`（逐行 JSON 流，配 `--verbose --include-partial-messages`）。要**结构化输出**用 `--json-schema '...'`，结果落在 `structured_output` 字段，配 `jq` 解析。（SRC-0245）
- **权限（CI 安全带）**：`--allowedTools "Bash,Read,Edit"` 白名单免确认；或用 `--permission-mode`：`dontAsk`（只跑 allow 规则 + 只读命令集，**锁死 CI 的首选**）、`acceptEdits`（自动批文件编辑 + 常见文件系统命令）。权限规则语法支持前缀匹配 `Bash(git diff *)`（注意 `*` 前的空格）。（SRC-0245）
- **会话续传**：`--continue`（接最近一次）/ `--resume <session_id>`（接指定，需同目录）。
- **当 linter 用**（把 loop 嵌进 build 脚本，**管道喂 diff 省掉 Bash 权限**）：
  ```json
  { "scripts": {
    "lint:claude": "git diff main | claude -p \"you are a typo linter. for each typo in this diff, report filename:line ...\""
  } }
  ```

### B. CI / GitHub Actions：`anthropics/claude-code-action@v1`（SRC-0205）

把 loop 钉到仓库上、跑在 GitHub runner（**关机也继续**）。最快路径：在终端 `claude` 里跑 `/install-github-app` 一键装好 GitHub App + secret。（SRC-0205）

- **两种模式自动检测**（v1）：评论里 `@claude …` → **interactive**（响应提及）；workflow 直接给 `prompt` → **automation**（立即跑）。
- **触发**：`issue_comment` / `pull_request_review_comment` / `issues` / `pull_request` / 甚至 `schedule`（cron，做每日报告）。
- **密钥红线**：`ANTHROPIC_API_KEY` **永远走 GitHub Secrets**，`${{ secrets.ANTHROPIC_API_KEY }}`，绝不硬编码进 workflow（呼应 M06 / §密钥红线）。App 要 Contents / Issues / Pull requests 的读写权限。
- **透传 CLI flag**：用 `claude_args` 把 `--max-turns` / `--model` / `--mcp-config` / `--allowedTools` 传进底层 CLI——**无人化安全带就在这里拧**（`--max-turns` 防跑飞、`--model` 控成本）。

最小 workflow（响应 `@claude` 提及）：

```yaml
name: Claude Code
on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]
jobs:
  claude:
    runs-on: ubuntu-latest
    steps:
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
```

带 prompt 的自动化（每日报告，注意 `claude_args` 控成本）：

```yaml
on:
  schedule:
    - cron: "0 9 * * *"
# ...
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          prompt: "总结昨天的提交和未关 issue"
          claude_args: "--max-turns 10 --model claude-sonnet-4-6"
```

> 用例：issue → 直接开 PR、修 PR 里的 bug、PR 自动审查（装 `code-review` plugin 跑其 skill）、cron 定时报告。它是 §二台阶②，建在 Agent SDK（台阶④）之上。

### C. 托管 PR 审查：Code Review（SRC-0207）——checker 的产品化

如果你只想要"每个 PR 自动被审"，不必自己写 workflow——CC 有**托管的 Code Review**（research preview，Team/Enterprise）：管理员在 admin 设置里一键开，**一队专门 agent 在 Anthropic 基建上并行分析 diff**（每个查一类问题）+ 一道 **verification step 核对真实代码行为、过滤误报** + 去重排序，最后以 inline 评论贴在出问题的行上。（SRC-0207）

- **这正是 M04「maker/checker · 对抗式审查」被做成了产品**：多 agent 各查一类 + 独立验证步骤杀误报。
- severity 分 🔴Important / 🟡Nit / 🟣Pre-existing；check run **中立、不阻塞 merge**（要卡门自己读 check run 的 severity JSON）。
- 触发：`Once after PR creation` / `After every push` / `Manual`；评论 `@claude review`（订阅后续 push）或 `@claude review once`（单次）手动触发。
- **定制**：`CLAUDE.md` 里的违规算 nit；`REVIEW.md`（仓库根）作**最高优先**注入每个 review agent，用来重定义 severity、限制 nit 数量、跳过路径、加仓库专属检查。
- 不想装 App 也行：任意 CC 会话里 `/code-review` **本地审当前 diff**（`--comment` 发评论、`--fix` 改工作区、`ultra` 走云端深审）。

### D. 事件驱动：channels（SRC-0208）——把事件推进"正在运行"的会话

channel 是**一个 MCP server**，把外部事件**推进你已经开着的** Claude Code 会话——区别于"另起一个云会话"或"被动等轮询"。可双向（chat bridge：你手机问、答案回到同一个聊天）。（SRC-0208）

- **机制**：事件以 `<channel source="...">` 的形式到达会话，Claude 读它、干活、调 channel 的 `reply` 工具回复。**事件只在会话开着时到达**——要常驻就把 `claude` 跑在后台 / 持久终端。
- **装与开**：作为 plugin 装（Telegram / Discord / iMessage + `fakechat` 本地 demo），然后**必须**用 flag 点名启用：`claude --channels plugin:telegram@claude-plugins-official`（光在 `.mcp.json` 里不够）。
- **安全**：每个 channel 维护 **sender allowlist**（pairing 配对加入，其余静默丢弃）；企业用 `channelsEnabled` 总开关 + `allowedChannelPlugins` 白名单。**无人值守注意**：碰到权限 prompt 会话会暂停；声明了 permission relay 的 channel 能把 prompt 转发给你远程批；`--dangerously-skip-permissions` 仅在可信环境用。
- **两个典型用法**：① **chat bridge**（从手机发起、在本机对真实文件干活）；② **webhook receiver**（CI / 错误追踪 / 部署管线的 webhook 推进一个"还记得你在 debug 什么"的会话）。
- **和邻居的区别**：web（新云沙箱）/ Slack（spawn 新 web 会话）/ 普通 MCP（拉取，不推送）/ Remote Control（你驱动会话）/ scheduled tasks（定时轮询）——channels 填的是"把外部事件**推进已运行的本地会话**"这个空位。

### E. 自建 loop：Agent SDK（SRC-0248, SRC-0249）

要完全掌控（自定义 app、生产自动化），用 **Agent SDK**：TS `@anthropic-ai/claude-agent-sdk` / Python `claude-agent-sdk`，给你和 Claude Code 同一套工具、agent loop、上下文管理，可编程。（SRC-0248）

```typescript
import { query } from "@anthropic-ai/claude-agent-sdk";
for await (const message of query({
  prompt: "Find and fix the bug in auth.ts",
  options: { allowedTools: ["Read", "Edit", "Bash"], maxTurns: 30, permissionMode: "acceptEdits" }
})) {
  if (message.type === "result") console.log(message.subtype, message.total_cost_usd);
}
```

- **vs Client SDK**：Anthropic Client SDK 给你裸 API，**tool loop 要你自己写**（`while stop_reason === "tool_use"`）；Agent SDK **替你跑完整个 loop**（§二#1 那张图它全包了）。（SRC-0248）
- **vs CLI**：同能力不同界面。交互开发 / 一次性任务用 **CLI**；CI/CD、自定义 app、生产自动化用 **SDK**。（SRC-0248）
- **vs Managed Agents**：Agent SDK 跑在**你的进程、你的基建**（操作你的文件、session 存你磁盘）；Managed Agents 是 Anthropic 托管的 REST API（跑在托管沙箱）。常见路径：SDK 本地原型 → Managed 上生产。（SRC-0248）
- **SDK 里的 hook 是进程内 callback 函数**（不是 M08 那种 shell 脚本），跑在你应用进程里、**不占 context**，同样能拦/改/续。`settingSources: ["project"]` 让 SDK 加载项目的 CLAUDE.md / skills / 文件系统 hooks。（SRC-0248, SRC-0249）

---

## 四、Codex 怎么做

形状高度一致——同样有 headless、CI Action、SDK；差别在**沙箱是一等公民**、以及**没有"把事件推进运行中会话"的对等原语**。

### A. headless：`codex exec`（SRC-0105）

```bash
codex exec "generate release notes for the last 10 commits" | tee release-notes.md
```

- 进度走 **stderr**、最终消息走 **stdout**（天然可管道）。
- flags：`--json`（JSONL 流，事件 `thread.started` / `turn.started` / `item.completed` / `turn.failed`——Codex 也把 loop 的 turn/item 暴露出来）、`-o/--output-last-message <path>`、`--output-schema <path>`（JSON Schema 结构化，对应 CC 的 `--json-schema`）、`--ephemeral`（不落 session 文件）、`--ignore-user-config` / `--ignore-rules`（对应 CC `--bare` 的"可复现"意图）、`--skip-git-repo-check`。
- **权限即沙箱**：`--sandbox` 默认 **read-only**，按需 `workspace-write` / `danger-full-access`（仅隔离 CI）。这是 Codex 的核心安全带。
- 管道与续传：`curl … | codex exec "…"`、`cat prompt.txt | codex exec -`；`codex exec resume --last "…"` / `codex exec resume <SESSION_ID>`。
- 认证：`CODEX_API_KEY=<key> codex exec --json "…"`。

### B. CI：`openai/codex-action@v1`（SRC-0104）

```yaml
name: Codex review
on:
  pull_request:
    types: [opened, synchronize, reopened]
jobs:
  codex:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v5
      - name: Run Codex
        uses: openai/codex-action@v1
        with:
          openai-api-key: ${{ secrets.OPENAI_API_KEY }}
          prompt-file: .github/codex/prompts/review.md
```

- action 帮你装 CLI、起 Responses API proxy、跑 `codex exec`。
- secret `OPENAI_API_KEY`（同样走 Secrets，别硬编码）；runner 用 Linux/macOS（Windows 需 `safety-strategy: unsafe`）；**先 `actions/checkout@v5`** 让 Codex 能读仓库。
- inputs：`prompt` / `prompt-file`、`sandbox`、`safety-strategy`（默认 `drop-sudo`）、`output-file`。
- 用例：PR 审查、CI 质量门、迁移 / release prep、patch 应用。

### C. 自建 loop：Codex SDK（SRC-0106）

```typescript
import { Codex } from "@openai/codex-sdk";
const codex = new Codex();
const thread = codex.startThread();
const result = await thread.run("Make a plan to diagnose and fix the CI failures");
```

- TS `@openai/codex-sdk`（Node 18+）/ Python `openai-codex`（3.10+，beta）。
- 模式：`new Codex()` → `startThread()`（或按 thread ID resume）→ `thread.run("…")`。options：`model`、`sandbox`（`read_only` / `workspace_write` / `full_access`）。
- 相比 `codex exec` CLI，SDK 给你更全面、可编程的状态管理与集成。

---

## 五、诚实差异：形状一致，三处实质不同

| 看点 | Claude Code | Codex |
|---|---|---|
| headless 命令 | `claude -p`（+ `--bare` 求可复现） | `codex exec`（+ `--ephemeral` / `--ignore-user-config`） |
| 结构化输出 | `--output-format json` + `--json-schema` | `--json`（JSONL）+ `--output-schema` |
| 权限/隔离的"主旋钮" | **权限模式** `--permission-mode`（dontAsk/acceptEdits/bypass）+ `--allowedTools` | **沙箱** `--sandbox`（默认 **read-only**）+ `safety-strategy`——沙箱是一等公民、默认更紧 |
| CI Action | `anthropics/claude-code-action@v1`，`@claude` 提及**自动检测** interactive/automation，`claude_args` 透传 | `openai/codex-action@v1`，`prompt`/`prompt-file`，需先 `checkout` |
| 托管 PR 审查 | **Code Review**（托管多 agent + verification + `REVIEW.md` 定制） | 靠 `codex-action` 跑 review prompt + auto-review（M04），无对等托管多 agent 产品 |
| 事件推进运行中会话 | **channels**（事件 push 进已开会话，双向） | **无对等原语**——靠 Automations（M07，定时轮询）/ webhook 触发新的 `codex exec` |
| 自建 loop SDK | Agent SDK（`query()` 自动跑 loop；hook 为进程内 callback；可加载 CLAUDE.md/skills） | Codex SDK（`startThread`/`run`） |
| agent loop 文档化 | 官方专页讲内部机制 + 五种消息类型规范 | JSONL 暴露 thread/turn/item 事件 |

> 共同形状：**无人化 = 把同一个 agent loop 投到离人更远的运行面（headless → CI → 事件驱动 → SDK），并用 turn/预算上限 + 权限/沙箱 + 停机条件三道写死的安全带替代"人在场"。** 最大的两个实质差异：① Codex 把**沙箱/权限**做成默认更紧的一等旋钮，CC 用权限模式；② CC 有 **channels**（把外部事件推进**正在运行**的会话）这个 Codex 没有对等物的原语——Codex 侧的事件驱动只能落到"定时轮询 / webhook 起新会话"。

---

## 六、双工具对照表

| 维度 | Claude Code | Codex |
|---|---|---|
| 非交互入口 | `claude -p` / `--print` | `codex exec` |
| 可复现 / 隔离环境 | `--bare`（跳过自动发现） | `--ephemeral` / `--ignore-user-config` / `--ignore-rules` |
| JSON / 流式 | `--output-format json\|stream-json` `--include-partial-messages` | `--json`（JSONL：thread/turn/item 事件） |
| 结构化 schema | `--json-schema` → `structured_output` | `--output-schema` `-o` |
| 轮次/预算上限 | `--max-turns`；SDK `maxTurns` / `maxBudgetUsd` | 脚本侧/ SDK 控 thread |
| 权限 / 沙箱 | `--permission-mode`（dontAsk/acceptEdits/bypass）+ `--allowedTools` | `--sandbox`（默认 read-only / workspace-write / danger-full-access）+ `safety-strategy` |
| 续传 | `--continue` / `--resume <id>` | `codex exec resume --last` / `resume <id>` |
| CI Action | `anthropics/claude-code-action@v1`（`@claude` 自动检测） | `openai/codex-action@v1`（先 `checkout`） |
| CI 密钥 | `ANTHROPIC_API_KEY`（GitHub Secrets） | `OPENAI_API_KEY`（GitHub Secrets） |
| 托管 PR 审查 | Code Review（多 agent + `REVIEW.md`）/ 本地 `/code-review` | `codex-action` + auto-review |
| 事件驱动 | channels（push 进运行中会话） | 无对等；Automations 轮询 / webhook 起新会话 |
| 自建 loop SDK | `@anthropic-ai/claude-agent-sdk`（`query()`） | `@openai/codex-sdk`（`startThread`/`run`） |

---

## 七、实操建议

1. **先想清"人不在时，这三道安全带各拧到几"**：能跑几轮（`--max-turns` / `maxTurns`）、未授权动作怎么办（权限模式 / 沙箱）、什么时候算干完（M07/M08 的停机）。这三件没定下来就别让 loop 无人化跑——这是无人化事故的头号来源。（SRC-0249, SRC-0245）
2. **CI 用 `--bare`（CC）/ `--ephemeral`+`--ignore-user-config`（Codex）求可复现**：别让"换台机器有不同的 hook / MCP"污染结果；要什么用 flag 显式传。（SRC-0245, SRC-0105）
3. **CI 权限就低不就高**：CC 优先 `--permission-mode dontAsk` + 精确 `--allowedTools "Bash(git diff *)"`；Codex 守住默认 `read-only`，只在隔离 CI 才 `danger-full-access`。`bypassPermissions` / `--dangerously-*` 只在**确定隔离**的环境用。（SRC-0245, SRC-0105）
4. **管道喂数据省权限**：`git diff | claude -p "…"` 比让它自己跑 `git diff` 更省一条 Bash 权限，也更可控。（SRC-0245）
5. **要机读结果就上结构化**：`--json` / `--json-schema`（CC）、`--json` / `--output-schema`（Codex），配 `jq`；**用 `ResultMessage.subtype` 判成败**（success 才有结果），别只看有没有输出。（SRC-0249, SRC-0245）
6. **密钥永远走 Secrets / 环境变量**：`ANTHROPIC_API_KEY` / `OPENAI_API_KEY` 绝不进 workflow 明文（呼应 M06 信任边界 / §密钥红线）。（SRC-0205, SRC-0104）
7. **选对台阶**：每个 PR 都想审 → Code Review / GitHub Actions；想从手机/把 CI 事件推进**正开着**的会话 → channels；要嵌进自己的产品/复杂编排 → Agent SDK；一次性脚本 / build 步骤 → headless。（SRC-0205, SRC-0207, SRC-0208, SRC-0248）
8. **持久规则放 CLAUDE.md，不放开场 prompt**：长 loop 会 compaction，开场 prompt 里的约束会被摘掉，CLAUDE.md 每轮重注入。（SRC-0249）

---

## 八、常见误解

- **误解："无人化只是把交互命令加个 `-p`。"** 不是。加 `-p` 容易，难的是**没人兜底后**必须提前写死 turn/预算上限、权限/沙箱、停机条件——交互式能"先跑着不行打断"，无人化不能。（SRC-0249, SRC-0245）
- **误解："`claude -p` 会自动用上我项目的 hook / CLAUDE.md。"** 默认会（它加载和交互一样的上下文）；但**加了 `--bare` 就不会**——bare 跳过自动发现，只认你显式传的 flag。CI 想可复现就该用 bare。（SRC-0245）
- **误解："loop 跑完有输出就算成功。"** 要看 `ResultMessage.subtype`：可能是 `error_max_turns` / `error_max_budget_usd`（撞上限被掐），**只有 `success` 才带真正的 `result`**。（SRC-0249）
- **误解："把规则写进开场 prompt 就行。"** 长会话会 compaction 摘掉旧消息，开场约束可能丢；持久规则放 CLAUDE.md（每轮重注入）。（SRC-0249）
- **误解："channels 就是另一个聊天机器人 / 跟 Slack 一样新起会话。"** 不是。channels 把事件**推进你已经开着的本地会话**（对你的真实文件、带着你刚才 debug 的上下文）；Slack/web 是 spawn 新会话，普通 MCP 是拉取不推送。（SRC-0208）
- **误解："Agent SDK = 直接调 API。"** 不是。Client SDK 才是裸 API、tool loop 自己写；Agent SDK **替你跑完整个 agent loop**。（SRC-0248）
- **误解："Codex 也能像 CC 那样把事件推进运行中的会话。"** 目前没有对等原语；Codex 侧事件驱动靠 Automations 定时轮询或 webhook 起一次新的 `codex exec`。（SRC-0208, SRC-0104）

---

## 九、主动回忆关卡（合上文档，用自己的话答）

1. 用自己的话画出 agent loop 的一轮：从"收到 prompt"到"返回结果"经过哪几步？**一个 turn** 到底指什么？loop 在什么条件下才停？为什么无人化时你必须会读 `ResultMessage.subtype`？
2. 无人化的四个台阶是什么？为什么说"它们不是四种工具，是同一个 loop 离人越来越远"？哪个台阶是其余三个的根？
3. "把人移出回路"后，哪三道安全带变成了唯一的防线？各自在 CC 和 Codex 里用什么旋钮拧？为什么交互式可以不提前拧、无人化必须提前拧？
4. `claude -p` 的 `--bare` 跳过了什么？为什么 CI 里推荐用它？要结构化、可机读的结果，CC 和 Codex 各用哪个 flag？怎么判断 loop 到底"成功"还是"撞上限"？
5. channels 和"另起一个云会话 / Slack / 普通 MCP / 定时轮询"分别有什么本质区别？它填的是哪个空位？为什么说这是 CC 相对 Codex 的一个实质差异？
6. Agent SDK 和 Client SDK、CLI、Managed Agents 各自的边界在哪？什么情况下你会从 `claude -p` 升级到 Agent SDK？SDK 里的 hook 和 M08 的 shell hook 有什么不同？
7. 场景应用：你要给一个团队仓库装"**每个 PR 自动审 + 测试不绿不准合**"的无人化 loop。请分别用 (a) CC 托管 Code Review、(b) CC GitHub Actions 自建 workflow、(c) Codex GitHub Action 三条路各设计一遍：触发事件、密钥怎么放、turn/权限/沙箱怎么拧、停机/卡门条件怎么定。再说一句：这三条路里哪条最接近 M04 的"maker/checker 对抗式审查"，为什么？（答到 2 分以上算过理解关）

> 评分：0=答不出 / 1=要翻原文 / 2=能独立解释 / 3=能独立应用并讲失败模式。

## 十、出师标准（能力，不是"读完了"）
- [ ] 能用自己的话讲清 **agent loop 的内部机制**（turn / 五种消息 / `ResultMessage.subtype` / compaction），并说清它为什么是无人化的地基。
- [ ] 能讲清**无人化四台阶**（headless → CI → channels → SDK）是"同一个 loop 离人越来越远"，并为给定需求选对台阶。
- [ ] 能说出**三道安全带**（turn/预算上限、权限/沙箱、停机条件），并在 CC（`--max-turns`/`--permission-mode`/`--allowedTools`/`--bare`）和 Codex（`codex exec`/`--sandbox`/`--output-schema`）里各拧一遍。
- [ ] 能写出最小可跑的 `claude -p` 管道命令（含结构化输出 + 权限白名单）和一个 GitHub Actions workflow（密钥走 Secrets、`claude_args` 控 turn/model）。
- [ ] 能说清 channels（推进运行中会话）vs 其它外部接入的区别、Code Review 是 M04 的产品化、Agent SDK vs Client/CLI/Managed 的边界，以及 CC/Codex 的两个实质差异（沙箱主旋钮 / channels 无对等）。
- [ ] 完成 `LAB-M09-01`（CC 版）或 `LAB-M09-01-codex`（Codex 版）。

## 十一、关联 lab
- `LAB-M09-01`（CC 版，见 `模块/090-headless-ci-lab.md`）
- `LAB-M09-01-codex`（Codex 版，见 `模块/090-headless-ci-lab-codex.md`）

---

## 本模块依据来源
- SRC-0249 — How the agent loop works · SDK（CC）https://code.claude.com/docs/en/agent-sdk/agent-loop.md
- SRC-0245 — Run Claude Code programmatically · headless（CC）https://code.claude.com/docs/en/headless.md
- SRC-0248 — Agent SDK overview（CC）https://code.claude.com/docs/en/agent-sdk/overview.md
- SRC-0205 — Claude Code GitHub Actions（CC）https://code.claude.com/docs/en/github-actions.md
- SRC-0207 — Code Review（CC）https://code.claude.com/docs/en/code-review.md
- SRC-0208 — Push events into a session with channels（CC）https://code.claude.com/docs/en/channels.md
- SRC-0105 — Non-interactive mode · codex exec（Codex）https://developers.openai.com/codex/noninteractive
- SRC-0104 — GitHub Action（Codex）https://developers.openai.com/codex/github-action
- SRC-0106 — Codex SDK（Codex）https://developers.openai.com/codex/sdk
