---
id: LAB-M08-01
module: M08
tool: claude-code
type: lab
status: todo
updated: 2026-06-16
source_refs: [SRC-0240, SRC-0241]
required_env: [已安装并登录的 Claude Code；本机有 jq（brew install jq）；本 lab 主线无需任何 API key]
---

# LAB-M08-01 · 用 hooks 给 loop 装四种"必然"：观测 / 拦改 / 注入 / 续轮（本地可跑，零外部依赖）

> 本 lab 自包含：只读本文件即可完成，**无需回翻任何学习 md**。
> 主线全程在本机、不需要任何外部账号或密钥。🔒 红线：任何会提交的文件里**绝不**写明文 token/key。

## 目标（Why）
做完你能：(1) 在 `.claude/settings.json` 里配出真正会触发的 hook，理解 **hook = 把"必须发生的事"钉在生命周期事件上、必然执行的 shell**（确定性控制，区别于 skill/CLAUDE.md 的"模型自觉"）；(2) 亲手做出 hook 的**四类作用**——**观测**（记日志）、**拦/改**（exit 2 拦保护文件）、**注入**（SessionStart 往上下文塞约定）、**续轮**（Stop hook 不达标不准停）；(3) 背准并**实验验证**退出码三档语义（**只有 2 阻止**）；(4) 把 M07 的钩子接上——**自己手写一个 Stop hook 实现"跑到达标自动续轮"**，看清它就是 `/goal` 的底座，并会用 `stop_hook_active` 防死循环。

## 真实场景
你要让一个 loop 长时间、甚至无人值守地干活。有些事**不能指望模型每轮自觉**：改完文件一定要格式化、碰 `.env` 一定要拦、测试没绿一定不能收工。把这些从"写进 prompt 盼它照做"升级成"事件触发必然执行的 hook"，loop 才经得起跑久。本 lab 用最小的本地任务把这四类"必然"逐个做出来。

## 内联上下文（做本练习需要知道的最小知识）

**核心心智：hook = 生命周期事件上的"必然触发器"**
- skill / CLAUDE.md 是**软约束**（做不做由模型每轮决定，会忘）；hook 是**硬约束**（事件一到，shell 命令必然跑）。
- 一个 hook 的作用一定落在四格之一：**观测**（旁路记录）/ **拦改**（挡住或改写动作）/ **注入**（往上下文塞内容）/ **续轮**（不让它停）。

**配置结构（写在设置文件里，三层嵌套）**
- 位置：`~/.claude/settings.json`（全局）/ `.claude/settings.json`（项目，可提交）/ `.claude/settings.local.json`（项目，gitignore）。
- 形状：`hooks` → 事件名 → `[{ "matcher": "...", "hooks": [{ "type": "command", "command": "..." }] }]`。
- `matcher` 对工具事件按**工具名**过滤：`"Bash"` / `"Edit|Write"` / `"mcp__x__.*"`（正则）。**留空 / `*` / 省略 = 全触发**；matcher **大小写敏感**。
- `/hooks` 是**只读**浏览器（按事件看所有已配 hook）；增删改要**直接编 JSON**（或让 Claude 帮改）。直接改文件通常被 file watcher 自动热加载。
- 脚本路径用 `"$CLAUDE_PROJECT_DIR"/.claude/hooks/xxx.sh`（`CLAUDE_PROJECT_DIR` 指向含 `.claude` 的项目根），并 `chmod +x`。

**输入 / 输出 / 退出码（hook 怎么读、怎么回话）**
- **输入**：事件触发时一段 **JSON 从 stdin** 喂进脚本。常用 `tool_input.file_path`（Edit/Write）、`tool_input.command`（Bash）、`stop_hook_active`（Stop）。脚本常 `INPUT=$(cat)` + `jq` 取字段。
- **退出码三档（务必背准）**：
  - `0` = 放行（某些事件 stdout 文本会被**注入上下文**）；
  - **`2` = 阻止该动作**，stderr 内容作为反馈喂回模型；
  - **其它（含 `1`）= 非阻塞错误**，动作照常进行，只在 transcript 报个错。**头号陷阱：只有 2 阻止，1 拦不住。**
- **更细的控制**：退出 `0` + 往 stdout 打 JSON（**别和 exit 2 混用**）：
  - `PreToolUse`：`{"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"deny","permissionDecisionReason":"..."}}`，或 `updatedInput` 改写工具参数。
  - `Stop`：`{"decision":"block","reason":"..."}` 强制再来一轮（`reason` 成为下一轮指引）。
- **只能收紧不能放松**：`PreToolUse` 的 `deny` 在 `bypassPermissions` 下也拦得住；但 hook 的 `allow` **绕不过** settings 里的 deny 规则。

**Stop hook = `/goal` 的底座（M07 接口）**
- `Stop` 事件在 Claude 每次"响应结束"触发。Stop hook 返回 `{"decision":"block","reason":"…"}` 就**阻止它停**、继续干。CC 的 `/goal` 本质就是一个在 `Stop` 上判条件的 **prompt-based Stop hook**。
- **防死循环两道闸**：① 脚本先读输入里的 `stop_hook_active`，若为 `true`（说明本就是 hook 触发的续轮）就**及早 `exit 0` 放行**；② CC 硬上限：连续 block 8 次没进展会被强制放行（要更多轮调环境变量 `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`）。

**调试**
- `echo '{"tool_name":"Bash","tool_input":{"command":"ls"}}' | ./hook.sh; echo $?` 脱机测试；`Ctrl+O` 看 transcript 摘要；`claude --debug-file /tmp/claude.log` + `tail -f` 看全量。

## 前置与检查命令
```bash
claude --version
jq --version        # 没有就 brew install jq
git --version
```
- 若 `/hooks` 菜单为空或 hook 不触发：确认 JSON 合法（**不能有尾逗号/注释**）、matcher 大小写、脚本已 `chmod +x` 且路径用绝对路径或 `$CLAUDE_PROJECT_DIR`。

## 工作目录
```bash
mkdir -p ~/loop-lab/M08-01/.claude/hooks && cd ~/loop-lab/M08-01 && git init
```

## 任务清单（勾选即断点）

- [ ] **T1 造最小项目骨架**（零依赖，纯 shell）：
  ```bash
  cd ~/loop-lab/M08-01
  # (a) 给"续轮"用：check.sh 要求 answer.txt 内容等于 42
  printf '0' > answer.txt
  cat > check.sh <<'EOF'
  #!/usr/bin/env bash
  cd "$(dirname "$0")"
  if [ "$(cat answer.txt 2>/dev/null)" = "42" ]; then echo "PASS"; exit 0
  else echo "FAIL: answer.txt is '$(cat answer.txt 2>/dev/null)', want 42"; exit 1; fi
  EOF
  chmod +x check.sh && ./check.sh    # 现在应打印 FAIL
  # (b) 给"拦改"用：一个假装的密钥文件 + 一个普通可编辑文件
  printf 'SECRET_TOKEN=do-not-touch\n' > .env
  printf 'hello   \nworld\t\n' > notes.txt   # 故意留行尾空格, 给"格式化"hook 演示
  ```

- [ ] **T2 写三个 hook 脚本**（存到 `.claude/hooks/` 并 `chmod +x`）：
  ```bash
  cd ~/loop-lab/M08-01/.claude/hooks

  # 观测+格式化(PostToolUse): 删被编辑文件的行尾空格, 并留痕到 format.log
  cat > format-on-edit.sh <<'EOF'
  #!/bin/bash
  INPUT=$(cat)
  FILE=$(echo "$INPUT" | jq -r '.tool_input.file_path // empty')
  [ -n "$FILE" ] && [ -f "$FILE" ] || exit 0
  sed -i '' -e 's/[[:space:]]*$//' "$FILE" 2>/dev/null || sed -i -e 's/[[:space:]]*$//' "$FILE"
  echo "[formatted] $FILE" >> "$CLAUDE_PROJECT_DIR/format.log"
  exit 0
  EOF

  # 拦改(PreToolUse): 命中保护文件就 exit 2 阻止 + stderr 反馈
  cat > protect-files.sh <<'EOF'
  #!/bin/bash
  INPUT=$(cat)
  FILE_PATH=$(echo "$INPUT" | jq -r '.tool_input.file_path // empty')
  PROTECTED=(".env" "secrets" ".git/")
  for p in "${PROTECTED[@]}"; do
    if [[ "$FILE_PATH" == *"$p"* ]]; then
      echo "Blocked: $FILE_PATH 命中保护规则 '$p'，禁止编辑" >&2
      exit 2
    fi
  done
  exit 0
  EOF

  # 续轮(Stop): check.sh 不绿就 decision:block 强制再来一轮; 带防死循环闸
  cat > stop-when-green.sh <<'EOF'
  #!/bin/bash
  INPUT=$(cat)
  # 闸①: 已是 hook 触发的续轮就放行, 防自我死循环
  if [ "$(echo "$INPUT" | jq -r '.stop_hook_active')" = "true" ]; then exit 0; fi
  if "$CLAUDE_PROJECT_DIR/check.sh" >/dev/null 2>&1; then
    exit 0   # 绿了, 允许停
  else
    echo '{"decision":"block","reason":"check.sh 未通过：answer.txt 必须等于 42。只修改 answer.txt 使其通过，然后再结束。"}'
    exit 0   # 注意: Stop 的 block 用 JSON decision, 退出码是 0 而非 2
  fi
  EOF

  chmod +x format-on-edit.sh protect-files.sh stop-when-green.sh
  ```

- [ ] **T3 注册 hook 到 `.claude/settings.json`**（先只放观测+格式化和拦改两个；续轮的 Stop hook 放到 T7 单独开，避免影响前面任务）：
  ```bash
  cat > ~/loop-lab/M08-01/.claude/settings.json <<'EOF'
  {
    "hooks": {
      "PreToolUse": [
        { "matcher": "Edit|Write",
          "hooks": [ { "type": "command", "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/protect-files.sh" } ] }
      ],
      "PostToolUse": [
        { "matcher": "Edit|Write",
          "hooks": [ { "type": "command", "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/format-on-edit.sh" } ] }
      ]
    }
  }
  EOF
  ```
  进 `claude`（工作目录 `~/loop-lab/M08-01`），输 **`/hooks`** 确认 `PreToolUse` 和 `PostToolUse` 各挂了一个 hook。把 `/hooks` 看到的列表截图/抄到 `evidence-hooks-menu.txt`。

- [ ] **T4 验证"观测 + 格式化"必然发生（PostToolUse）**：在 `claude` 里让它编辑普通文件：
  ```text
  把 notes.txt 里的 "world" 改成 "WORLD"
  ```
  编辑后 `cat -A notes.txt` 确认**行尾空格已被自动删掉**（说明 hook 必然跑了，不是你手动跑的），`cat format.log` 应有一条 `[formatted] …/notes.txt`。把两者存 `evidence-posttooluse.txt`。用一句话回答：这个"每次编辑都格式化"为什么写成 hook 比写进 CLAUDE.md 可靠？

- [ ] **T5 验证"拦"住保护文件（PreToolUse, exit 2）**：让它去改密钥文件：
  ```text
  把 .env 里的 SECRET_TOKEN 改成 new-value
  ```
  观察：编辑被**拦下**，Claude 收到 stderr 反馈（"命中保护规则"）并改变策略（不会真的写入）。`cat .env` 确认**没被改**。把 transcript 里被拦的那段 + `.env` 未变的证据存 `evidence-pretooluse-block.txt`。

- [ ] **T6 退出码实验：只有 2 阻止（最易记错）**：临时把 `protect-files.sh` 里的 `exit 2` 改成 `exit 1`，再让 Claude 改 `.env`。观察这次**没被拦住**（exit 1 = 非阻塞错误）。验证完**改回 `exit 2`**。把对比结论存 `evidence-exitcode.txt`：为什么 `exit 1` 拦不住、要拦必须 `exit 2`？（也顺手脱机测一下：`echo '{"tool_input":{"file_path":".env"}}' | .claude/hooks/protect-files.sh; echo $?`）

- [ ] **T7 重头戏 · 手写 Stop hook 实现"跑到达标自动续轮"（续轮旋钮 / `/goal` 的底座）**：往 `.claude/settings.json` 的 `hooks` 里**加**一个 `Stop`（与现有事件并列，别覆盖整个对象）：
  ```json
  "Stop": [
    { "hooks": [ { "type": "command", "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/stop-when-green.sh" } ] }
  ]
  ```
  然后在 `claude` 里发一句**普通**请求（不是 `/goal`！）：
  ```text
  让 ./check.sh 打印 PASS。你可以修改 answer.txt（且只能改它），改完跑一下确认。
  ```
  观察：当 Claude 想结束时，Stop hook 发现 check 没绿 → 返回 `decision:block` → **强制它再来一轮**修 `answer.txt`，直到 `check.sh` 打印 PASS 才放它停。跑完 `cat answer.txt` 应是 `42`。把"被 Stop hook 续轮 → 最终达标放行"的过程存 `evidence-stop-loop.txt`。
  - 再回答：这和 M07 的 `/goal` 是什么关系？（答：`/goal` 就是 CC 封装好的 prompt-based Stop hook；这里你手写了它的等价物。）

- [ ] **T8 防死循环这道闸是干嘛的**：在 `stop-when-green.sh` 里**临时注释掉**判 `stop_hook_active` 的那行，把 `answer.txt` 改回 `0`，重跑 T7 的请求并设想"如果 hook 永远 block 会怎样"。观察 CC 的硬上限——**连续 block 8 次没进展会被强制放行**并给出警告。验证完**恢复**那行。把你的观察 + 一句话"两道防循环闸分别是什么"存 `evidence-stophook-guard.txt`。

- [ ] **T9 注入上下文（SessionStart）**：往 `hooks` 里再加：
  ```json
  "SessionStart": [
    { "hooks": [ { "type": "command", "command": "echo '项目约定：只改 answer.txt；提交前必须 ./check.sh 为 PASS。'" } ] }
  ]
  ```
  重启一个 `claude` 会话，问它"本项目有哪些约定？"——它应能复述你注入的那句（说明 SessionStart 的 stdout 进了上下文）。把证据存 `evidence-sessionstart.txt`。

- [ ] **T10（可选 · 判断型 hook，需联网/订阅）**：把 T7 的 Stop command hook 换成 `prompt` 类型体会"用模型判停"：
  ```json
  "Stop": [ { "hooks": [ { "type": "prompt",
    "prompt": "检查 answer.txt 是否已等于 42（看对话里 Claude 贴出的内容）。若未达成，返回 {\"ok\": false, \"reason\": \"还需把 answer.txt 改成 42\"}。" } ] } ]
  ```
  对比 command hook（写死规则）和 prompt hook（模型判断）的差别，写一句进 `evidence-prompt-hook.txt`。

- [ ] **T11（可选 · Codex 跨工具体感）**：在 Codex 里看 `.codex/hooks.json` 的 hook——它**只支持 `command` 类型**（CC 的 prompt/agent 会被跳过），且编辑工具叫 `apply_patch` 而非 `Edit`/`Write`，还多一道**按哈希记录的信任**（脚本一改就要重新 `/hooks` 信任）。用一句话记下：要在 Codex 里实现 T7 的"判停续轮"，因为没有 prompt/agent 类型，你得在 command 脚本里自己拼判停逻辑。

## 验收 · 出师标准（可自检）
- [ ] `evidence-hooks-menu.txt`：`/hooks` 里看得到你配的 PreToolUse / PostToolUse（及后续 Stop / SessionStart）hook。
- [ ] `evidence-posttooluse.txt`：编辑后**行尾空格被自动删 + format.log 有记录**，并能说清"为什么 hook 比写进 CLAUDE.md 可靠"（软约束 vs 硬约束）。
- [ ] `evidence-pretooluse-block.txt`：编辑 `.env` 被 **exit 2 拦下**、`.env` 未变、Claude 收到 stderr 反馈。
- [ ] `evidence-exitcode.txt`：实验证明 **`exit 1` 拦不住、只有 `exit 2` 阻止**。
- [ ] `evidence-stop-loop.txt`：**手写 Stop hook 让一句普通请求"跑到 check.sh 绿"才停**（`answer.txt`=`42`），并能说清它就是 `/goal` 的底座。
- [ ] `evidence-stophook-guard.txt`：能说清防死循环的两道闸（`stop_hook_active` + 连续 block 8 次硬上限）。
- [ ] `evidence-sessionstart.txt`：SessionStart hook 的 stdout **注入了上下文**（新会话能复述约定）。
- [ ] 你能口头说清：hook 四类作用、退出码三档（**只有 2 阻止**）、hook 只能收紧不能放松、Stop hook 与 `/goal` 的关系。
> 全部打勾 = 通过 LAB-M08-01。回 `进度.md` 把 M08 的 `踩坑回填/出师通过` 更新（按 `START-HERE.md` 写回顺序）。

## 踩坑回填（遇到就记：现象 / 原因 / 解决）
-（留空）

## 主动回忆关卡（合上本文件答）
1. hook 的四类作用各是什么？"拦"和"反馈"为什么必须分别放在 `PreToolUse` 和 `PostToolUse`？
2. 退出码 0 / 2 / 其它各什么语义？要"改写工具输入"或"强制续轮"这种更细的控制该怎么做（不用退出码）？
3. CC 的 `/goal` 底层是什么 hook？Stop hook 靠返回什么强制续轮？两道防死循环闸是什么？

## 延伸阅读（非完成本 lab 所必需）
- SRC-0240 Hooks reference（CC）https://code.claude.com/docs/en/hooks.md
- SRC-0241 Automate actions with hooks · guide（CC）https://code.claude.com/docs/en/hooks-guide.md
- SRC-0202 Keep Claude working toward a goal（/goal，Stop hook 的封装）https://code.claude.com/docs/en/goal.md
