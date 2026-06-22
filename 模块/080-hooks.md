---
id: M08
title: Hooks（生命周期注入）
type: module
status: doing
updated: 2026-06-16
source_refs: [SRC-0240, SRC-0103, SRC-0241]
---

# M08 · Hooks（生命周期注入）

## 一句话结论

**前七个模块让 loop 能干活，但"干活时一定要发生的事"（编辑后必格式化、危险命令必拦下、活没干完不准停）你还在指望 LLM 每轮自觉去做——它会忘。Hooks 就是把这些"必然"从"指望模型选择"降到"生命周期事件触发、必然执行的 shell 命令"：确定性控制，不靠运气。** 记住一句：**skill 是"建议模型做"，hook 是"到点强制做"——前者归 LLM 判断，后者归你写死。** 而这正好补上 M07 留的那个钩子：CC 的 `/goal` 本质就是一个 **prompt-based Stop hook**，"上轮结束就续、脚本/模型判停"这套 loop 控制的最底层旋钮，就是 Stop hook。CC 把 hook 做成五种类型（含用模型判断的 `prompt`/`agent`）的成熟体系；Codex 的 hook 协议字段几乎与 CC 同形，但**只支持 `command` 一种类型**（`prompt`/`agent`/`async` 会被解析但跳过），且多一道**按哈希记录的信任机制**。（SRC-0240, SRC-0103）

---

## 一、为什么重要：loop 里"必然要发生的事"不能靠模型自觉

到 M07 为止，你的 loop 有记忆、技能、分工、隔离、外部工具、自动心跳。但有一类需求前面所有原语都覆盖不了——**"每次都必须发生、不容模型选择性遗忘"的动作**：

- 每次改完文件，**必须**跑一遍格式化 / lint，不是"如果模型记得"。
- 任何会动 `.env` / `package-lock.json` / `.git/` 的编辑，**必须**被拦下。
- 这一轮活没干完（测试没绿），**必须**自动再来一轮，而不是模型说"我觉得差不多了"就停。
- 会话开始 / 压缩之后，**必须**把项目约定重新注入上下文，免得它失忆乱来。

你可能想"那我写进 CLAUDE.md / skill 不就行了"。区别是致命的：**CLAUDE.md 和 skill 是给模型的指令，做不做、什么时候做，最终由模型每轮自己决定**——而模型会忘、会偷懒、会在长 loop 里漂移（这正是 M02「agent 会忘」的老问题）。**Hook 不是指令，是触发器**：它绑在 agent 生命周期的具体事件上（"工具调用前""响应结束时""会话启动时"），事件一到，你的 shell 命令**必然执行**，模型无从跳过。官方一句话点破：hook 提供的是 **deterministic control（确定性控制），确保某些动作总会发生，而不依赖 LLM 选择去跑它们**。（SRC-0240, SRC-0241）

> 一句话定位：**skill / CLAUDE.md = 软约束（模型判断要不要做）；hook = 硬约束（到点必然做）。** Loop 越自动、越无人值守，你越需要把关键动作从软约束升级成硬约束——否则 loop 跑得越久，漂移与事故的概率越大。

---

## 二、核心心智模型

### 1）hook = 在 agent 生命周期的"接缝"上钉一个必然执行的钩子
agent 的一轮不是一个黑盒，而是一条有许多"接缝"的流水线。hook 就是在这些接缝上钉钩子：

```mermaid
flowchart TB
    S(["SessionStart<br/>会话启动/恢复/压缩后"]) --> U(["UserPromptSubmit<br/>你的 prompt 进模型前"])
    U --> M["模型思考 → 决定调用工具"]
    M --> PRE(["PreToolUse<br/>工具执行前 · 可拦/可改"])
    PRE --> T["工具真正执行<br/>(Bash / Edit / Write / MCP…)"]
    T --> POST(["PostToolUse<br/>工具成功后 · 旁路反馈"])
    POST --> M
    M --> STOP(["Stop<br/>本轮响应结束 · 可强制续轮"])
    STOP -->|放行| END(["收手"])
    STOP -->|decision: block| M
```
- 每个**圆角节点**都是一个可挂 hook 的事件；事件一到，匹配的 shell 命令必然跑。
- 关键四类事件先记牢：**`PreToolUse`**（执行前，能拦/能改输入）、**`PostToolUse`**（执行后，能反馈但**改不回**）、**`UserPromptSubmit`/`SessionStart`**（往上下文里**注入**内容）、**`Stop`**（响应结束，能**强制再来一轮**）。（SRC-0240）

### 2）hook 只做四件事：观测 · 拦改 · 注入 · 续轮
不管多复杂，一个 hook 的作用一定落在这四格之一：

| 作用 | 典型事件 | 机制 | 例子 |
|---|---|---|---|
| **观测**（旁路记录，不干预） | PostToolUse / Notification | 退出 0，干自己的事 | 把每条 Bash 命令追加进日志、需要输入时弹桌面通知 |
| **拦 / 改**（挡住或改写动作） | PreToolUse / PermissionRequest | 退出 **2** 阻止 + stderr 反馈；或 JSON `permissionDecision: deny` / `updatedInput` 改写 | 拦下 `rm -rf`、禁止编辑 `.env`、把 `grep` 改写成 `rg` |
| **注入**（往上下文塞内容） | SessionStart / UserPromptSubmit | 退出 0，stdout 文本进上下文 | 压缩后重新注入项目约定、prompt 进模型前补一段规范 |
| **续轮**（不让它停） | Stop / SubagentStop | JSON `decision: "block"` + `reason` | 测试没绿就强制再干一轮（`/goal` 的底层） |

### 3）退出码就是 hook 的"语言"（最容易记错的地方）
command hook 通过 **退出码** 跟 agent 对话，三档语义务必背准：（SRC-0240, SRC-0241）

```mermaid
flowchart LR
    H["hook 脚本跑完"] --> C{"退出码?"}
    C -->|"0"| OK["放行。<br/>(某些事件: stdout 注入上下文)"]
    C -->|"2"| BLOCK["阻止该动作。<br/>stderr 作为反馈喂回模型"]
    C -->|"其它(含 1)"| ERR["非阻塞错误。<br/>动作照常进行, 只在 transcript 报个错"]
```
- **只有 `2` 会阻止**——这是头号陷阱：很多人以为 `exit 1` 能拦，错，`1` 被当成非阻塞错误，动作照样发生。（SRC-0240）
- 想要比"拦/不拦"更细的控制（改写输入、强制续轮、自定权限决定），就 **退出 0 + 往 stdout 打一段 JSON**；**别把 exit 2 和 JSON 混用**（exit 2 时 JSON 会被忽略）。（SRC-0241）

### 4）确定性 ↔ 判断：hook 的两端
hook 的默认形态是 **command（确定性 shell）**——规则写死、零模型介入。但有些"必然"需要**判断**（"所有任务真的都做完了吗？""这条命令符不符合安全策略？"）。CC 为此把 hook 延伸出**用模型来判**的类型，于是 hook 横跨一条轴：

```
确定性 ←———————————————————————→ 判断
command        prompt(单轮LLM)        agent(多轮+可读文件/跑命令)
(写死规则)      (Haiku 判 yes/no)     (子代理验证后再判, 实验性)
```
- 这条轴把全书串了起来：**`prompt` hook 就是 `/goal` 的判停器**（M07）；**`agent` hook 就是把 M04 的 checker 钉死在生命周期上**（如"Stop 时跑测试、不绿不准停"）。hook 不只是格式化脚本，它是**把判断也变成"必然发生"的挂载点**。（SRC-0240, SRC-0241）

---

## 三、Claude Code 怎么做（SRC-0240, SRC-0241）

### A. 配在哪：`settings.json` 的 `hooks` 块 + `/hooks` 只读菜单
hook 写在设置文件里（不是单独文件），按作用域分层、**就近合并**：（SRC-0240）

| 位置 | 作用域 | 可分享 |
|---|---|---|
| `~/.claude/settings.json` | 你所有项目 | 否（本机） |
| `.claude/settings.json` | 单个项目 | ✅ 可提交进仓库 |
| `.claude/settings.local.json` | 单个项目 | 否（gitignore） |
| Managed policy（企业托管） | 全组织 | ✅ 管理员控 |
| Plugin `hooks/hooks.json` | 启用该插件时 | ✅ 随插件分发 |
| Skill/agent frontmatter | 该组件活跃期间 | ✅ 写在组件里 |

结构是**三层嵌套**：`hooks` → 事件名 → 一组 `{matcher, hooks:[{type, command, …}]}`：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "jq -r '.tool_input.file_path' | xargs npx prettier --write" }
        ]
      }
    ]
  }
}
```
- **`/hooks` 是只读浏览器**：按事件分组看所有已配 hook（事件 / matcher / 类型 / 来源文件 / 命令）。增删改要**直接编辑 JSON**（或让 Claude 帮你改）。直接改文件通常会被 file watcher 自动热加载。（SRC-0241）
- **`matcher`（过滤器）**：对工具事件按**工具名**过滤——`"Bash"`（精确）、`"Edit|Write"`（或）、`"mcp__github__.*"`（正则，匹配某 MCP server 的所有工具）。**留空 / `*` / 省略 = 全触发**；matcher **大小写敏感**。MCP 工具命名是 `mcp__<server>__<tool>`，要匹配整台 server 必须用正则。（SRC-0240, SRC-0241）
- **`if` 字段**（v2.1.85+）：在 matcher（按工具名）之上再按**参数**过滤，用 permission 规则语法，如 `"if": "Bash(git *)"` 只在 git 子命令时才起 hook 进程。它是 best-effort（解析不了就 fail-open 照跑），**硬性 allow/deny 仍该用 permission 系统而非 hook**。（SRC-0241）

### B. hook 怎么读输入、怎么回话
- **输入**：事件触发时，agent 把一段 **JSON 从 stdin** 喂给你的脚本。公共字段有 `session_id` / `cwd` / `hook_event_name` / `permission_mode`；工具事件还带 `tool_name` / `tool_input`（如 Bash 的 `tool_input.command`）；PostToolUse 多 `tool_response`；UserPromptSubmit 带 `prompt`；Stop 带 `stop_hook_active`。脚本常用 `INPUT=$(cat)` 收下、`jq` 取字段。（SRC-0240, SRC-0241）
- **回话**：见 §二#3 的退出码三档。要结构化控制就退出 0 + JSON，关键字段：
  - 通用：`continue`（false 直接整体停 Claude）、`systemMessage`（给用户的提示）、`suppressOutput`。
  - `PreToolUse`：`hookSpecificOutput.permissionDecision` = `allow` / `deny` / `ask`（+`permissionDecisionReason`），或 `updatedInput` 改写工具参数。
  - `Stop` / `PostToolUse` / `UserPromptSubmit`：顶层 `decision: "block"` + `reason`（语义随事件不同）。
- **关键约束**：`PreToolUse` hook 在权限模式检查**之前**就跑——所以 `deny` 即便在 `bypassPermissions` / `--dangerously-skip-permissions` 下也能拦住，你能强制一条用户改权限模式也绕不过的策略。**反过来不成立**：hook 返回 `allow` 不能绕过 settings 里的 deny 规则——**hook 只能收紧，不能放松**。（SRC-0240, SRC-0241）

### C. 五种 hook 类型（确定性 → 判断）
`type` 决定这个 hook 怎么跑，CC 有五种：（SRC-0240, SRC-0241）

| type | 怎么跑 | 用在 |
|---|---|---|
| `command` | 跑 shell 命令（最常用，确定性） | 格式化、lint、拦命令、注入、记日志 |
| `http` | 把事件 JSON POST 到一个 URL，响应体用同样 JSON 格式回 | 团队共享的审计/策略服务 |
| `mcp_tool` | 调一台已连 MCP server 的工具 | 把 MCP 能力接进生命周期 |
| `prompt` | 把输入 + 你的提示发给一个模型（默认 Haiku），让它回 `{"ok": true/false, "reason": …}` | **要判断、不要写死规则**（如 Stop 时判"任务都完了吗"） |
| `agent` | spawn 一个能读文件 / 跑命令的子代理验证后再判（实验性，默认 60s/最多50轮工具） | 判断**需要核对代码库实际状态**（如 Stop 时真的跑测试看绿不绿） |

```json
{ "hooks": { "Stop": [ { "hooks": [
  { "type": "prompt",
    "prompt": "检查所有任务是否完成。若没完成，返回 {\"ok\": false, \"reason\": \"还差什么\"}。" }
] } ] } }
```

### D. 重头戏：Stop hook —— `/goal` 的底座，loop 控制的最底层旋钮
M07 说过"三种让会话自己接着跑：`/goal`（模型判条件）、`/loop`（时间到）、**Stop hook**（脚本/prompt 决定停，最灵活）"，并点明 **`/goal` 本质是一个 prompt-based Stop hook 的包装**。这里把底座讲透：（SRC-0240, SRC-0202）

- **机制**：`Stop` 事件在 Claude 每次"响应结束"时触发。你的 Stop hook 返回 **`{"decision": "block", "reason": "…"}`** 就能**阻止它停下**——对话继续，`reason` 成为下一轮的指引。这正是"跑到达标自动续轮"的底层实现：把"达标了吗"的判断写进 Stop hook，没达标就 block。
- **`/goal` = 它的封装**：你 `/goal <条件>` 时，CC 注册了一个在每个 `Stop` 上触发的 **prompt hook**，由小快模型读对话判条件——不成立就 `decision: block` 强制续轮。所以你完全可以**不用 `/goal`、自己写一个 Stop hook** 实现更定制的停机逻辑（如 `agent` hook 真去跑测试）。
- **防死循环的两道闸**（务必记）：① 输入里的 **`stop_hook_active`** 字段——若已是 `true` 说明本就是 hook 触发的续轮，脚本应**及早 `exit 0` 放行**，否则会自己跟自己死循环；② CC 有硬上限：**Stop hook 连续 block 8 次没进展就被强制放行**，需要更多轮用环境变量 `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` 调高。（SRC-0241）
- **边界**：Stop hook 在 Claude **每次**响应结束都触发（不只"任务完成"那一刻），用户主动打断时**不**触发（那是 `StopFailure`）。

```bash
#!/bin/bash
INPUT=$(cat)
# 闸①: 已是 hook 触发的续轮就放行, 防死循环
if [ "$(echo "$INPUT" | jq -r '.stop_hook_active')" = "true" ]; then exit 0; fi
# 自定停机判断: 测试不绿就强制续轮
if ! npm test --silent >/dev/null 2>&1; then
  echo '{"decision":"block","reason":"测试未全绿，请继续修复直到 npm test 通过"}'
fi
exit 0
```

### E. 实操 · 调试（SRC-0241）
- **写 hook 的两条路**：直接编 `settings.json`，或**直接让 Claude 帮你写**（描述需求即可）。
- **脱机测试**：`echo '{"tool_name":"Bash","tool_input":{"command":"ls"}}' | ./my-hook.sh; echo $?` ——手动喂样例 JSON、看退出码。
- **看哪跑了**：`Ctrl+O` 切 transcript 看每个 hook 一行摘要（成功静默 / 阻塞显 stderr）；要全量（哪些匹配、退出码、stdout/stderr）用 **`claude --debug-file /tmp/claude.log`** 再 `tail -f`，或会话中 `/debug`。
- **三个高频坑**：① **找不到脚本** → 用绝对路径或 `${CLAUDE_PROJECT_DIR}`，并 `chmod +x`；② **JSON 解析失败** → 多半是你的 shell profile 启动时无条件 `echo` 把输出混进了 hook 的 JSON，用 `if [[ $- == *i* ]]` 包住只在交互 shell 打印；③ **`jq: command not found`** → 装 `jq` 或改用 Python/Node 解析。（SRC-0241）

---

## 四、Codex 怎么做（SRC-0103）

Codex 的 hook **协议与 CC 高度同形**——同一套事件名、同一套 `hookSpecificOutput` / `permissionDecision` / `decision:block` 字段、同样 stdin 喂 JSON、同样退出码 0/2 语义。这印证了 LE 的核心论点："hook 这个形状与工具无关。"但有两处实质差异要记牢。（SRC-0103）

### A. 配在哪：`.codex/hooks.json` 或 `config.toml` 的 `[hooks]`
- **发现位置**（按优先级）：`~/.codex/hooks.json` → `~/.codex/config.toml`（内联 `[hooks]`）→ `<repo>/.codex/hooks.json` → `<repo>/.codex/config.toml` → 插件捆绑。结构与 CC 一致（`hooks` → 事件 → `{matcher, hooks:[{type,command,…}]}`），也能写成 TOML：
```toml
[[hooks.PreToolUse]]
matcher = "^Bash$"
[[hooks.PreToolUse.hooks]]
type = "command"
command = '/usr/bin/python3 "$(git rev-parse --show-toplevel)/.codex/hooks/policy.py"'
timeout = 30
```
- **事件**：SessionStart / SubagentStart / PreToolUse / PermissionRequest / PostToolUse / PreCompact / PostCompact / UserPromptSubmit / SubagentStop / Stop——与 CC 主干一一对应。PreToolUse 匹配 `Bash` / `apply_patch` / MCP 名（注意 Codex 编辑工具叫 **`apply_patch`**，不是 CC 的 `Edit`/`Write`）。
- **输入字段**与 CC 几乎同名（`session_id`/`cwd`/`hook_event_name`/`tool_name`/`tool_input`/`tool_response`/`stop_hook_active`…），turn 级事件多一个 `turn_id`。

### B. 差异一：只支持 `command` 类型
Codex 的 hook **目前只支持 `type: "command"`**（跑 shell 脚本）。CC 的 `prompt` / `agent` / `async: true` 在 Codex 里会被**解析但跳过**。（SRC-0103）
> 含义：CC 那条"确定性 ↔ 判断"轴，在 Codex 这边只有**确定性**这一端是原生的。你要"用模型判停"（CC 的 prompt-hook 式 `/goal`），在 Codex 得在 `command` 脚本里**自己去调一次模型 API**来判——回到 M07 的诚实差异（Codex 没有内置 loop-until-success，要自己拼）。

### C. 差异二：按哈希记录的 hook 信任机制
因为 hook 跑任意 shell，Codex 多一道**信任闸**：（SRC-0103）
- 非托管的 command hook **首次/变更后需你显式 review 并信任**，信任**按 hook 的哈希记录**——脚本一改、哈希变了就重新要你确认。
- 项目级 hook 只有在 `.codex/` 被信任时才加载；用 **`/hooks`** CLI 审查/信任；一次性自动化可用 **`--dangerously-bypass-hook-trust`** 跳过（顾名思义，慎用）。
- 企业：`requirements.toml` 里的 **managed hooks** 由策略标记为可信、用户不可禁；`allow_managed_hooks_only = true` 关掉用户/插件 hook 只留托管。

### D. 决定 / 续轮：同 CC 写法
- `PreToolUse` 用 `hookSpecificOutput.permissionDecision: "deny"/"allow"`（+`updatedInput` 改写命令）；多个 hook 同时判时 **`deny` 胜出**。
- `Stop` / `SubagentStop` 用 `{"decision":"block","reason":…}` 强制续轮，输入同样带 `stop_hook_active`——和 CC 一模一样（只是没有 CC 那个 prompt-hook 便捷封装）。
- 安全执行：hook 在会话 `cwd` 下跑；同一事件多个匹配 hook **并发**启动，互不阻止彼此启动。

---

## 五、诚实差异：hook 的形状一致，成熟度与"判断端"不同

| 看点 | Claude Code | Codex |
|---|---|---|
| hook 类型 | **五种**：command / http / mcp_tool / **prompt** / **agent** | **只有 command**（prompt/agent/async 解析但跳过） |
| "用模型判断"是否原生 | ✅ `prompt`/`agent` hook 开箱 | ❌ 要在 command 脚本里自己调模型 |
| `/goal` 这种封装 | ✅ `/goal` = prompt-based Stop hook | ❌ 无（Stop hook 要手写） |
| 信任机制 | 信任来源 + `/hooks` 审查 + `disableAllHooks` | **按哈希记录信任** + 项目需信任 `.codex/` + `--dangerously-bypass-hook-trust` |
| 编辑工具名 | `Edit` / `Write` | **`apply_patch`** |
| 协议字段 | `hookSpecificOutput`/`permissionDecision`/`decision:block`/`stop_hook_active` | **同名同义**（高度趋同） |

> 形状（生命周期事件 + 退出码 + 拦/改/注入/续轮四作用 + 只能收紧不能放松）两边一致；差别在 **CC 把"判断型 hook"做成了原生类型、还封装出 `/goal`，Codex 只给你确定性的 `command`、把判断留给你在脚本里自己拼**——和 M07 "Codex 的自动续轮要手搓"是同一个差异的两个侧面。

---

## 六、双工具对照表

| 维度 | Claude Code | Codex |
|---|---|---|
| 配置文件 | `~/.claude/settings.json` / `.claude/settings.json` / `.local` | `~/.codex/hooks.json` / `.codex/hooks.json` / `config.toml [hooks]` |
| 浏览/管理 | `/hooks`（只读）+ 直接编 JSON | `/hooks`（审查+信任）+ 编 JSON/TOML |
| 主要事件 | PreToolUse / PostToolUse / UserPromptSubmit / Stop / SubagentStop / SessionStart / Notification / PreCompact… | 同主干（SessionStart/PreToolUse/PostToolUse/UserPromptSubmit/Stop/SubagentStop/PreCompact/PostCompact…） |
| 工具事件 matcher | 工具名（`Bash`/`Edit\|Write`/`mcp__…`）+ `if` 参数过滤 | 工具名（`Bash`/`apply_patch`/`mcp__…`），正则 |
| hook 类型 | command / http / mcp_tool / prompt / agent | **仅 command** |
| 退出码语义 | 0 放行 / **2 阻止** / 其它非阻塞错误 | 同 |
| 结构化输出 | 退出0 + JSON（`permissionDecision`/`decision:block`/`updatedInput`） | 同名字段 |
| 拦工具调用 | PreToolUse `deny`（权限检查前，bypass 也拦得住） | PreToolUse `deny`（多 hook 时 deny 胜） |
| 强制续轮 | Stop `decision:block` + `stop_hook_active` 防循环 + 8次block cap | Stop `decision:block` + `stop_hook_active` |
| "判停"封装 | `/goal`（prompt-based Stop hook） | 无，手写 Stop command hook |
| 注入上下文 | SessionStart/UserPromptSubmit 的 stdout | 同（plain text 作 developer context） |
| 信任/安全 | 只启用可信来源 + `/hooks` 审 + `disableAllHooks` + 企业 `allowManagedHooksOnly` | **哈希信任** + 项目信任 + `requirements.toml` managed |

> 共同形状：**hook = 把"必然要发生的事"钉在生命周期事件上、用退出码/JSON 表达放行·拦改·注入·续轮、且只能收紧不能放松。** 差别在判断端的原生度与信任机制的形态。

---

## 七、实操建议

1. **先问"这是软约束还是硬约束"**：要不要"模型每次都得做、不容遗忘"？要 → hook；只是"希望它知道/倾向于做" → CLAUDE.md / skill。把判断错配成软约束，是长 loop 漂移和事故的头号来源。（SRC-0240）
2. **退出码只记一条铁律：只有 `2` 阻止**。要拦就 `exit 2` + 往 stderr 写清原因（它会喂回模型让它改）；要更细控制就 `exit 0 + JSON`，且**别和 exit 2 混用**。（SRC-0240, SRC-0241）
3. **拦改写在 `PreToolUse`，记录/反馈放 `PostToolUse`**：PostToolUse 时工具**已执行、撤不回**，只能反馈不能阻止；真要拦必须在 Pre。（SRC-0241）
4. **格式化/lint 这类用 `PostToolUse` + `Edit|Write` matcher**：`jq -r '.tool_input.file_path' | xargs npx prettier --write`——这是最常见、最值钱的一个 hook。（SRC-0241）
5. **Stop hook 一定先判 `stop_hook_active` 再决定 block**，否则自己跟自己死循环；需要多轮收敛就调 `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`。能用 `/goal` 就别手写（`/goal` 已封装好这套）。（SRC-0240, SRC-0241）
6. **要"判断"而非"规则"就用 `prompt`/`agent` hook（CC）**：`prompt` 够判简单 yes/no；`agent` 用于需读文件/跑命令核对实际状态（如 Stop 时真跑测试）。Codex 无此类型，得在 `command` 脚本里自己调模型。（SRC-0240, SRC-0103）
7. **安全是红线**：hook 跑**任意 shell、用户全权限**——只启用可信来源、定期 `/hooks` 审查 `.claude/settings.json`、密钥永远走环境变量（`http` hook 的 `allowedEnvVars` / 别把 token 写进 command）。Codex 善用哈希信任、别随手 `--dangerously-bypass-hook-trust`。（呼应 M06 信任边界 / §密钥红线）（SRC-0240, SRC-0103）
8. **脚本用绝对路径/`${CLAUDE_PROJECT_DIR}` 并 `chmod +x`，上线前 `echo JSON | ./hook.sh` 脱机测一遍**，调试用 `claude --debug-file`。（SRC-0241）

---

## 八、常见误解

- **误解："`exit 1` 能拦住动作。"** 不能。**只有 `exit 2` 阻止**；`1` 和其它码都是非阻塞错误，动作照常发生。（SRC-0240）
- **误解："`PostToolUse` hook 能撤销刚才的编辑/命令。"** 不能。工具已执行，PostToolUse 只能反馈、不能回滚；要拦必须在 `PreToolUse`。（SRC-0241）
- **误解："hook 返回 `allow` 能绕过我 settings 里的 deny 规则 / 让它在 bypass 模式下也能跑。"** 反了。hook **只能收紧不能放松**：`deny` 连 bypass 都拦得住，但 `allow` 绕不过 deny 规则。（SRC-0240, SRC-0241）
- **误解："Stop hook 会一直 block 把 loop 卡死。"** 有两道闸：脚本要先判 `stop_hook_active` 放行，CC 还有"连续 block 8 次强制放行"的硬上限。（SRC-0241）
- **误解："把规则写进 CLAUDE.md/skill 和写成 hook 一样。"** 不一样。CLAUDE.md/skill 是**软约束**（模型自己决定做不做），hook 是**硬约束**（事件到必然执行）。要"必然"就得用 hook。（SRC-0240）
- **误解："Codex 的 hook 和 CC 一样能用 `prompt`/`agent` 类型判断。"** 不能。Codex **只支持 `command`**，判断要在脚本里自己调模型。（SRC-0103）
- **误解："matcher 留空 = 不触发。"** 反了。**留空/`*`/省略 = 全触发**；且 matcher 大小写敏感，`bash` 匹配不到 `Bash`。（SRC-0240, SRC-0241）

---

## 九、主动回忆关卡（合上文档，用自己的话答）

1. 同样想让 loop "每次改完文件都格式化"，写进 CLAUDE.md/skill 和写成 hook 有什么**本质区别**？为什么长 loop 里这个区别会致命？
2. command hook 的退出码 0 / 2 / 其它各是什么语义？哪个会"阻止动作"？哪个最容易被误以为能拦？要"改写工具输入/强制续轮"这种更细的控制该怎么做（不用退出码）？
3. hook 的四类作用（观测/拦改/注入/续轮）各对应哪些典型事件？"拦"和"反馈"为什么必须分别放在 `PreToolUse` 和 `PostToolUse`？
4. 把 M07 的钩子接上：CC 的 `/goal` 在底层是什么 hook？Stop hook 靠返回什么来"强制再来一轮"？防止它死循环的两道闸是什么？
5. CC 的五种 hook 类型里，哪两种是"用模型判断"而非"写死规则"？各适合什么场景？这条"确定性↔判断"轴怎么把 M04（maker/checker）和 M07（`/goal`）串起来？
6. Codex 的 hook 相比 CC 最实质的两个差异是什么？如果你想在 Codex 里实现"测试不绿就自动再来一轮"，因为没有 `prompt`/`agent` 类型，你会怎么在 `command` 脚本里拼出来？
7. 场景应用：你在跑一个**无人值守**的夜间重构 loop（M07 的 routines/automation）。请用 hook 给它装三道闸：① 任何对 `migrations/` 和 `.env` 的写入**必须**被拦下；② 每次编辑后**必须**跑 lint，不过就反馈给模型；③ 单元测试没全绿**不准**结束这轮、自动续轮（带防死循环）。分别用哪个事件、退出码/JSON 怎么写、CC 和 Codex 各怎么落地？再说一句：为什么这三道闸用 hook 而不是写进 prompt？（答到 2 分以上算过理解关）

> 评分：0=答不出 / 1=要翻原文 / 2=能独立解释 / 3=能独立应用并讲失败模式。

## 十、出师标准（能力，不是"读完了"）
- [ ] 能讲清 **hook（硬约束/确定性触发）vs skill·CLAUDE.md（软约束/模型判断）** 的本质区别，并为给定需求选对。
- [ ] 能背准退出码三档语义（**只有 2 阻止**），并知道何时改用 `exit 0 + JSON`（`permissionDecision`/`updatedInput`/`decision:block`），知道 hook **只能收紧不能放松**。
- [ ] 能在 CC 用 `settings.json` 配出：① PostToolUse 自动格式化；② PreToolUse 拦保护文件（exit 2 + stderr）；③ Stop hook 自定义续轮（含 `stop_hook_active` 防循环），并能 `claude --debug-file` 调试。
- [ ] 能说清 Stop hook 是 `/goal` 的底座、五种 hook 类型与"确定性↔判断"轴，以及 Codex 的两个实质差异（只 command / 哈希信任）与变通。
- [ ] 完成 `LAB-M08-01`（CC 版）或 `LAB-M08-01-codex`（Codex 版）。

## 十一、关联 lab
- `LAB-M08-01`（CC 版，见 `模块/080-hooks-lab.md`）
- `LAB-M08-01-codex`（Codex 版，见 `模块/080-hooks-lab-codex.md`）

---

## 本模块依据来源
- SRC-0240 — Hooks reference（CC）https://code.claude.com/docs/en/hooks.md
- SRC-0103 — Hooks（Codex）https://developers.openai.com/codex/hooks
- SRC-0241 — Automate actions with hooks · guide（CC）https://code.claude.com/docs/en/hooks-guide.md
- 关联：SRC-0202 — Keep Claude working toward a goal（/goal, CC，Stop hook 的封装）https://code.claude.com/docs/en/goal.md
