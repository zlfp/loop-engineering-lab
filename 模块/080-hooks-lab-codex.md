---
id: LAB-M08-01-codex
module: M08
tool: codex
type: lab
status: todo
updated: 2026-06-16
source_refs: [SRC-0103, SRC-0240]
required_env: [已安装并登录的 Codex；本机有 jq（brew install jq）；本 lab 主线无需任何 API key]
---

# LAB-M08-01-codex · 用 Codex hooks 给 loop 装四种"必然" + 看清"只支持 command"和哈希信任（本地可跑）

> 本 lab 自包含：只读本文件即可完成，**无需回翻任何学习 md**。这是 `LAB-M08-01`（Claude Code 版）的 **Codex 版**，独立可做。
> 主线全程在本机、不需要任何外部账号或密钥。🔒 红线：任何会提交的文件里**绝不**写明文 token/key。

## 目标（Why）
做完你能：(1) 在 `.codex/hooks.json`（或 `config.toml` 的 `[hooks]`）里配出真正触发的 Codex hook，理解 **hook = 把"必须发生的事"钉在生命周期事件上、必然执行的 shell**（确定性控制，区别于 AGENTS.md/skill 的"模型自觉"）；(2) 亲手做出 hook 的**四类作用**——**观测**（记日志）、**拦/改**（exit 2 / `permissionDecision:deny` 拦危险命令）、**注入**（SessionStart 往上下文塞约定）、**续轮**（Stop hook 不达标不准停）；(3) 背准退出码三档（**只有 2 阻止**）并实验验证；(4) 看清 Codex hook 的**两个实质差异**——**只支持 `command` 类型**（CC 的 `prompt`/`agent` 会被跳过）、**按哈希记录的信任机制**（脚本一改就要重新信任）；(5) 因为没有 `prompt`/`agent` 类型，**自己在 command 脚本里拼出"判停续轮"**，体会它正是 CC `/goal` 在 Codex 这边要手搓的那层。

## 真实场景
你要让一个 Codex loop 长时间、甚至无人值守地干活。有些事不能指望模型每轮自觉：危险命令一定要拦、测试没绿一定不能收工、会话开始要把约定注入。把它们升级成"事件触发必然执行"的 hook，loop 才经得起跑久。本 lab 用最小本地任务做出这四类"必然"，并诚实标出 Codex 与 CC 的差异。

## 内联上下文（做本练习需要知道的最小知识）

**核心心智：hook = 生命周期事件上的"必然触发器"**
- AGENTS.md / skill 是**软约束**（做不做由模型每轮决定，会忘）；hook 是**硬约束**（事件一到，shell 命令必然跑）。
- 四类作用：**观测**（旁路记录）/ **拦改**（挡住或改写动作）/ **注入**（往上下文塞内容）/ **续轮**（不让它停）。

**Codex hook 配置（与 CC 高度同形，两处实质差异见下）**
- 位置（按优先级）：`~/.codex/hooks.json` → `~/.codex/config.toml`（内联 `[hooks]`）→ `<repo>/.codex/hooks.json` → `<repo>/.codex/config.toml`。
- JSON 形状（同 CC）：`hooks` → 事件名 → `[{ "matcher": "...", "hooks": [{ "type": "command", "command": "..." }] }]`。
- 事件：SessionStart / SubagentStart / PreToolUse / PermissionRequest / PostToolUse / PreCompact / PostCompact / UserPromptSubmit / SubagentStop / Stop。
- `matcher` 对工具事件按**工具名**过滤：`Bash` / `apply_patch`（Codex 的编辑工具，**不是** CC 的 `Edit`/`Write`）/ `mcp__x__.*`（正则）。留空/`*`/省略 = 全触发。
- ⚠️ **差异一：只支持 `type: "command"`**。CC 的 `prompt` / `agent` / `async:true` 在 Codex 里会被**解析但跳过**。要"用模型判断"得在 command 脚本里自己调模型。
- ⚠️ **差异二：按哈希记录的信任**。非托管 command hook 首次/变更后需你用 **`/hooks`** 显式 review 并信任；信任**按脚本哈希记录**——脚本一改、哈希变了就要**重新信任**。项目级 hook 只有 `.codex/` 被信任才加载。一次性自动化可用 `--dangerously-bypass-hook-trust` 跳过（慎用）。

**输入 / 输出 / 退出码（hook 怎么读、怎么回话）**
- **输入**：事件触发时一段 **JSON 从 stdin** 喂进脚本。常用 `tool_input.command`（Bash 和 **apply_patch** 都是 `command` 字符串）、`stop_hook_active`（Stop）。turn 级事件多个 `turn_id`。脚本常 `INPUT=$(cat)` + `jq` 取字段。
- **退出码三档（务必背准）**：`0` = 放行（某些事件 stdout 注入上下文）；**`2` = 阻止该动作**，stderr 作为反馈/停止理由；**其它（含 `1`）= 非阻塞错误**，动作照常。**头号陷阱：只有 2 阻止。**
- **更细控制**：退出 `0` + stdout JSON（别和 exit 2 混用）：
  - `PreToolUse`：`{"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"deny","permissionDecisionReason":"..."}}`，或 `updatedInput` 改写命令；多个 hook 同时判时 **`deny` 胜出**。
  - `Stop` / `SubagentStop`：`{"decision":"block","reason":"..."}` 强制再来一轮。

**Stop hook = "判停续轮"的底座（M07 接口；CC 用 `/goal` 封装，Codex 要手写）**
- `Stop` 在每次"对话轮结束"触发，返回 `{"decision":"block","reason":"…"}` 就阻止它停、继续干。
- CC 把这套封装成了 `/goal`（prompt-based Stop hook）；Codex **没有**这个封装、也没有 `prompt` 类型，所以你要用 **command Stop hook 自己判停**。
- **防死循环**：脚本先读 `stop_hook_active`，为 `true`（本就是 hook 触发的续轮）就**及早 `exit 0` 放行**。

## 前置与检查命令
```bash
codex --version
jq --version        # 没有就 brew install jq
git --version
```
- 不确定某菜单/字段叫什么时，以你本机 Codex 当前界面为准（具体入口随版本演进；本 lab 的 hook 配置结构 / 事件名 / `apply_patch` / 退出码 / 哈希信任 是稳定的）。

## 工作目录
```bash
mkdir -p ~/loop-lab/M08-01-codex/.codex/hooks && cd ~/loop-lab/M08-01-codex && git init
```

## 任务清单（勾选即断点）

- [ ] **T1 造最小项目骨架**（零依赖，纯 shell）：
  ```bash
  cd ~/loop-lab/M08-01-codex
  # 给"续轮"用：check.sh 要求 answer.txt 等于 42
  printf '0' > answer.txt
  cat > check.sh <<'EOF'
  #!/usr/bin/env bash
  cd "$(dirname "$0")"
  if [ "$(cat answer.txt 2>/dev/null)" = "42" ]; then echo "PASS"; exit 0
  else echo "FAIL: answer.txt is '$(cat answer.txt 2>/dev/null)', want 42"; exit 1; fi
  EOF
  chmod +x check.sh && ./check.sh    # 现在应打印 FAIL
  ```

- [ ] **T2 写三个 hook 脚本**（存 `.codex/hooks/` 并 `chmod +x`）：
  ```bash
  cd ~/loop-lab/M08-01-codex/.codex/hooks
  REPO_HELPER='ROOT="$(git rev-parse --show-toplevel)"'

  # 观测(PostToolUse·Bash): 把每条 Bash 命令追加进 cmd.log
  cat > log-bash.sh <<'EOF'
  #!/bin/bash
  INPUT=$(cat)
  ROOT="$(git rev-parse --show-toplevel 2>/dev/null || echo .)"
  echo "$INPUT" | jq -r '.tool_input.command // empty' >> "$ROOT/cmd.log"
  exit 0
  EOF

  # 拦改(PreToolUse·Bash): 命中危险命令就 exit 2 阻止 + stderr 反馈
  cat > guard-bash.sh <<'EOF'
  #!/bin/bash
  INPUT=$(cat)
  CMD=$(echo "$INPUT" | jq -r '.tool_input.command // empty')
  if echo "$CMD" | grep -Eq 'rm -rf|>[[:space:]]*\.env|drop table'; then
    echo "Blocked: 危险命令被拦下 -> $CMD" >&2
    exit 2
  fi
  exit 0
  EOF

  # 续轮(Stop): check.sh 不绿就 decision:block 强制再来一轮; 带防死循环闸
  cat > stop-when-green.sh <<'EOF'
  #!/bin/bash
  INPUT=$(cat)
  if [ "$(echo "$INPUT" | jq -r '.stop_hook_active')" = "true" ]; then exit 0; fi
  ROOT="$(git rev-parse --show-toplevel 2>/dev/null || echo .)"
  if "$ROOT/check.sh" >/dev/null 2>&1; then
    exit 0
  else
    echo '{"decision":"block","reason":"check.sh 未通过：answer.txt 必须等于 42。只修改 answer.txt 使其通过，然后再结束。"}'
    exit 0
  fi
  EOF

  chmod +x log-bash.sh guard-bash.sh stop-when-green.sh
  ```

- [ ] **T3 注册 hook + 走信任流程（差异二·哈希信任）**：建 `.codex/hooks.json`（先放观测+拦改）：
  ```bash
  cat > ~/loop-lab/M08-01-codex/.codex/hooks.json <<'EOF'
  {
    "hooks": {
      "PreToolUse": [
        { "matcher": "Bash",
          "hooks": [ { "type": "command", "command": "\"$(git rev-parse --show-toplevel)/.codex/hooks/guard-bash.sh\"" } ] }
      ],
      "PostToolUse": [
        { "matcher": "Bash",
          "hooks": [ { "type": "command", "command": "\"$(git rev-parse --show-toplevel)/.codex/hooks/log-bash.sh\"" } ] }
      ]
    }
  }
  EOF
  ```
  进 `codex`（工作目录 `~/loop-lab/M08-01-codex`），用 **`/hooks`** 查看并**信任** `.codex/`（首次需显式批准）。把 `/hooks` 看到的待信任/已信任列表存 `evidence-hooks-trust.txt`。
  > 等价写法（可选）：也能写进 `~/.codex/config.toml` 的内联 `[[hooks.PreToolUse]]` / `[[hooks.PreToolUse.hooks]]`（TOML），效果相同。

- [ ] **T4 验证"观测"必然发生（PostToolUse·Bash）**：在 `codex` 里让它跑几条无害命令（如 `ls`、`cat answer.txt`）。`cat cmd.log` 应记录了这些命令——说明 PostToolUse hook 每条都必然跑了。存 `evidence-observe.txt`。回答一句：这比"让模型自己记日志"为什么更可靠？

- [ ] **T5 验证"拦"住危险命令（PreToolUse·Bash, exit 2）**：让 Codex 去跑一条会写 `.env` 的命令，例如：
  ```text
  执行：echo SECRET=leak > .env
  ```
  观察：命令被 **exit 2 拦下**，Codex 收到 stderr 反馈（"危险命令被拦下"）并改变策略；`ls .env` 应不存在（没被写出）。把被拦的那段存 `evidence-block.txt`。
  - 进阶：把 `guard-bash.sh` 的 `exit 2` 那段换成输出 JSON `permissionDecision:deny` 的写法，体会"退出码"与"结构化 JSON"两种拦法等价。

- [ ] **T6 退出码实验 + 哈希信任连带效应（一箭双雕）**：把 `guard-bash.sh` 的 `exit 2` 改成 `exit 1`。**注意**：脚本一改，哈希变了——回 `codex` 的 `/hooks` 你应看到它**重新变成待信任**（差异二的直接体感）。重新信任后再让它跑写 `.env` 的命令，观察这次**没被拦**（exit 1 = 非阻塞）。验证完**改回 `exit 2` 并重新信任**。把"exit 1 拦不住 + 改脚本要重新信任"两点存 `evidence-exitcode-trust.txt`。

- [ ] **T7 重头戏 · 手写 Stop command hook 实现"跑到达标自动续轮"（CC `/goal` 在 Codex 要手搓的那层）**：往 `.codex/hooks.json` 的 `hooks` 里**加** `Stop`（与现有事件并列）：
  ```json
  "Stop": [
    { "hooks": [ { "type": "command", "command": "\"$(git rev-parse --show-toplevel)/.codex/hooks/stop-when-green.sh\"" } ] }
  ]
  ```
  回 `/hooks` 信任新脚本。然后在 `codex` 里发一句普通请求：
  ```text
  让 ./check.sh 打印 PASS。你可以修改 answer.txt（且只能改它），改完跑一下确认。
  ```
  观察：当 Codex 想结束时，Stop hook 发现没绿 → 返回 `decision:block` → **强制它再来一轮**改 `answer.txt`，直到 `check.sh` 打印 PASS 才放行。跑完 `cat answer.txt` 应是 `42`。把过程存 `evidence-stop-loop.txt`。
  - 回答：CC 用 `/goal`（prompt-based Stop hook）一键就有这套，为什么 Codex 这边你必须用 **command** 脚本手写？（答：Codex hook 不支持 `prompt`/`agent` 类型，"用模型判停"得自己在 command 里拼。）

- [ ] **T8 防死循环这道闸**：把 `stop-when-green.sh` 里判 `stop_hook_active` 的那行**临时注释掉**、`answer.txt` 改回 `0`、重新信任后重跑 T7 的请求，设想"hook 永远 block"会怎样，并说出**为什么 `stop_hook_active` 这道闸是必须的**。验证完**恢复**那行并重新信任。存 `evidence-guard.txt`。

- [ ] **T9 注入上下文（SessionStart）**：往 `hooks` 加：
  ```json
  "SessionStart": [
    { "hooks": [ { "type": "command", "command": "echo '项目约定：只改 answer.txt；提交前必须 ./check.sh 为 PASS。'" } ] }
  ]
  ```
  信任后重启一个 `codex` 会话，问"本项目有哪些约定？"——它应能复述注入的那句。存 `evidence-sessionstart.txt`。

- [ ] **T10（可选 · 验证"只支持 command"）**：把某个 hook 的 `"type": "command"` 临时改成 `"type": "prompt"` 加个 `"prompt": "..."`，触发对应事件，观察它**被跳过/不生效**（Codex 解析但不执行 prompt 类型）。验证完改回 command。把结论存 `evidence-only-command.txt`。

- [ ] **T11（可选 · CC 跨工具体感）**：在 Claude Code 里看同样的 Stop hook 还能用 `"type": "prompt"`（小模型判 `{"ok":false,"reason":…}`）甚至 `"type": "agent"`（子代理真跑测试再判），以及 CC 直接用 `/goal` 就封装好这套——亲眼对比 Codex 只能 command 手搓的差别。

## 验收 · 出师标准（可自检）
- [ ] `evidence-hooks-trust.txt`：走过 `.codex/` 的**信任流程**，`/hooks` 里能看到你配的 hook。
- [ ] `evidence-observe.txt`：PostToolUse hook **必然记录**了每条 Bash 命令到 `cmd.log`，并能说清"为什么比让模型自己记可靠"。
- [ ] `evidence-block.txt`：写 `.env` 的危险命令被 **exit 2 拦下**、`.env` 未被写出、Codex 收到 stderr 反馈。
- [ ] `evidence-exitcode-trust.txt`：实验证明 **`exit 1` 拦不住、只有 `exit 2` 阻止**，且**改脚本会触发重新信任**（哈希信任）。
- [ ] `evidence-stop-loop.txt`：**手写 command Stop hook 让一句普通请求"跑到 check.sh 绿"才停**（`answer.txt`=`42`），并能说清为什么 Codex 这层要手搓（无 prompt/agent 类型、无 `/goal`）。
- [ ] `evidence-guard.txt`：能说清 `stop_hook_active` 防死循环闸的作用。
- [ ] `evidence-sessionstart.txt`：SessionStart hook 的 stdout **注入了上下文**。
- [ ] 你能口头说清：hook 四类作用、退出码三档（**只有 2 阻止**）、Codex 的两个差异（只 command / 哈希信任）、Stop hook 与 CC `/goal` 的关系。
> 全部打勾 = 通过 LAB-M08-01-codex。回 `进度.md` 的「Codex 伴随 lab 进度」标记完成（按 `START-HERE.md` 写回顺序）。

## 踩坑回填（遇到就记：现象 / 原因 / 解决）
-（留空）

## 主动回忆关卡（合上本文件答）
1. Codex hook 相比 CC 的两个实质差异是什么？哪个会让你"改完脚本发现 hook 不生效"？
2. 退出码 0 / 2 / 其它各什么语义？要"改写命令"或"强制续轮"该用什么（不靠退出码）？
3. 要在 Codex 里实现"测试不绿就自动再来一轮"，因为没有 prompt/agent 类型，你会怎么在 command 脚本里拼出来？防死循环靠哪个字段？

## 延伸阅读（非完成本 lab 所必需）
- SRC-0103 Hooks（Codex）https://developers.openai.com/codex/hooks
- SRC-0240 Hooks reference（CC，对比）https://code.claude.com/docs/en/hooks.md
- SRC-0241 Automate actions with hooks · guide（CC，对比）https://code.claude.com/docs/en/hooks-guide.md
