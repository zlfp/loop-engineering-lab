---
id: LAB-M09-01
module: M09
tool: claude-code
type: lab
status: todo
updated: 2026-06-16
source_refs: [SRC-0245, SRC-0249, SRC-0205, SRC-0248]
required_env: [已安装并登录的 Claude Code；本机有 jq（brew install jq）与 git；主线会真实调用你已登录的 Claude（消耗订阅/额度）但无需额外 API key；可选任务 T11 需 ANTHROPIC_API_KEY]
---

# LAB-M09-01 · 用 `claude -p` 把 loop 无人化跑起来：headless 三件套 + 三道安全带（本地可跑）

> 本 lab 自包含：只读本文件即可完成，**无需回翻任何学习 md**。
> 主线全程在本机一个小项目里跑 `claude -p`（非交互模式），**会真实调用你已登录的 Claude**，但不需要任何额外 API key。🔒 红线：任何会提交的文件里**绝不**写明文 token/key。

## 目标（Why）
做完你能：(1) 用 **`claude -p`（headless / 非交互模式）**把一次 loop 变成一条可管道、可脚本的命令，理解它是 CI / SDK / 事件驱动的**共同根**；(2) 亲手拧无人化的**三道安全带**——**轮次上限**（`--max-turns`，并读懂撞上限的 `ResultMessage.subtype`）、**权限**（`--allowedTools` / `--permission-mode`）、**可复现**（`--bare`）；(3) 拿到**机读结果**（`--output-format json` + `jq`、`--json-schema` 结构化），并用 `subtype` 判 loop 到底"成功"还是"被掐"；(4) 把 loop **嵌进脚本**当项目级 linter；(5) 看清 GitHub Actions / Agent SDK 只是同一个 headless loop 的不同投放场。

## 真实场景
你想让"跑测试并修好失败"这件事不再每次都手动起一个会话，而是变成 CI 里的一个 step、build 脚本里的一行、或半夜自动触发的任务。第一步永远是：**先让它在本机非交互地、安全地跑一次**。本 lab 用一个故意写错的小脚本，让你在**没人盯屏**的设定下把三道安全带逐个拧出来——因为无人化的真正难点不是"加个 `-p`"，而是"没人兜底后怎么把 loop 框住"。

## 内联上下文（做本练习需要知道的最小知识）

**核心心智：headless = 非交互地起一次 agent loop**
- 交互式 `claude` 默认"你在场、能随时打断"；`claude -p "<prompt>"` 是**非交互模式**：起一次 loop，跑完直接返回，**没人临场纠偏**。
- agent loop 的一轮：收 prompt → 模型评估并响应（文本 和/或 调工具）→ 执行工具 → 结果喂回 → 重复，直到某轮**不再调任何工具**就结束。一次"工具往返"= **一个 turn**。
- **无人化时，三个旋钮从"可选"变成"唯一安全带"**：能跑几轮（`--max-turns`）、未授权动作怎么办（权限模式 / `--allowedTools`）、什么时候算干完（停机条件，见 M07/M08）。交互式可以"先跑着不行就打断"，无人化必须**按回车前就写死**。

**`claude -p` 关键 flag（背这几个就够开干）**
- `claude -p "<prompt>"`：非交互。所有 CLI flag 都能用。
- 管道：读 stdin、写 stdout——`cat x.txt | claude -p "..." > out.txt`（stdin 上限 10MB）。
- `--output-format text|json|stream-json`：`json` 带 `result` / `session_id` / `total_cost_usd` / `subtype` 等元信息；`--json-schema '<JSONSchema>'` 让结构化结果落在 `structured_output` 字段。
- `--allowedTools "Bash,Read,Edit"`：白名单，列出的工具免确认（支持前缀规则 `Bash(git diff *)`，注意 `*` 前有空格）。
- `--permission-mode dontAsk`：不在 allow 规则/只读命令集里的一律拒绝（**锁死 CI 首选**）；`acceptEdits`：自动批文件编辑 + 常见文件系统命令。
- `--bare`：**跳过**对 hooks / skills / plugins / MCP / auto memory / CLAUDE.md 的自动发现 → 换台机器结果一样（CI 推荐）。需要什么用 flag 显式传。
- `--continue`（接最近一次）/ `--resume <session_id>`（接指定，需同目录）。

**怎么判断 loop 到底干完没（无人化必会）**
- 看 `--output-format json` 里的 **`subtype`**：`success`（**只有它带真正的 `result` 文本**）/ `error_max_turns`（撞轮次上限被掐）/ `error_max_budget_usd` / `error_during_execution`。
- **别只看"有没有输出"就当成功**——撞上限也会返回，但没干完。

## 前置与检查命令
```bash
claude --version
jq --version        # 没有就 brew install jq
git --version
```
- `claude -p` 若提示未登录：先在交互式 `claude` 里登录一次。
- 本 lab 主线**不需要** `ANTHROPIC_API_KEY`（用你已登录的 Claude）；只有可选的 Agent SDK 任务 T11 需要。

## 工作目录
```bash
mkdir -p ~/loop-lab/M09-01 && cd ~/loop-lab/M09-01 && git init
```

## 任务清单（勾选即断点）

- [ ] **T1 造最小项目骨架**（零依赖，纯 shell：一个有 bug 的脚本 + 测试 + 一个带 typo 的文档）：
  ```bash
  cd ~/loop-lab/M09-01
  # (a) 故意算错的脚本：应该相加, 却写成了相减
  cat > add.sh <<'EOF'
  #!/usr/bin/env bash
  # adds two numbers
  echo $(( $1 - $2 ))
  EOF
  chmod +x add.sh
  # (b) 测试：add 2 3 应得 5
  cat > test.sh <<'EOF'
  #!/usr/bin/env bash
  got=$(./add.sh 2 3)
  if [ "$got" = "5" ]; then echo PASS; exit 0; else echo "FAIL: add 2 3 = $got, want 5"; exit 1; fi
  EOF
  chmod +x test.sh
  ./test.sh                       # 现在应打印 FAIL
  # (c) 给 linter 用的带 typo 文档
  printf 'This sentance has a typo. The qiuck brown fox.\n' > notes.txt
  ```

- [ ] **T2 第一个 headless 调用（只读，体会非交互）**：
  ```bash
  claude -p "用一句话说明 add.sh 是干什么的、有没有 bug" --allowedTools "Read"
  ```
  观察：它**没有进入交互界面**，跑完直接把答案打到 stdout 就退出了。把输出存 `evidence-headless-basic.txt`。一句话回答：这跟你平时进 `claude` 聊有什么本质不同？

- [ ] **T3 管道化 · 把 loop 当 typo linter**（headless 最经典用法）：
  ```bash
  cat notes.txt | claude -p "you are a typo linter. 列出每个拼写错误, 格式 'word -> correction', 别的都不要输出。" > typos.txt
  cat typos.txt
  ```
  观察：loop 像普通命令行工具一样**吃 stdin、吐 stdout、可重定向**。存 `evidence-pipe.txt`。

- [ ] **T4 结构化 / 机读输出（`--output-format json` + `--json-schema`）**：
  ```bash
  # (a) json 信封: 看 result / session_id / total_cost_usd / subtype
  claude -p "notes.txt 里有几个拼写错误? 只回一个数字。" --allowedTools "Read" --output-format json | tee out.json | jq '{subtype, result, cost: .total_cost_usd, sid: .session_id}'
  # (b) json-schema 强约束结构化输出
  cat notes.txt | claude -p "extract the misspelled words" --output-format json \
    --json-schema '{"type":"object","properties":{"typos":{"type":"array","items":{"type":"string"}}},"required":["typos"]}' \
    | jq '.structured_output'
  ```
  观察：`structured_output` 是严格符合你 schema 的 JSON——这才是能喂给下游脚本的形态。存 `evidence-structured.txt`，写一句：为什么无人化 / CI 里要用结构化输出而不是自由文本？

- [ ] **T5 安全带① · 轮次上限（`--max-turns`）+ 读 `subtype` 判成败**（重头戏）：先用**极小**上限让它**撞墙**：
  ```bash
  claude -p "运行 ./test.sh, 找出并修复 add.sh 里的 bug, 直到 ./test.sh 打印 PASS。" \
    --allowedTools "Bash,Read,Edit" --max-turns 1 --output-format json | jq '.subtype'
  ```
  观察：很可能打印 **`"error_max_turns"`**——它**没修完就被掐了**（1 轮不够）。`./test.sh` 此时多半还是 FAIL。这就是"有返回 ≠ 成功"的活证据。把 subtype + test 结果存 `evidence-maxturns-hit.txt`。
  - 一句话回答：如果你只判断"命令有没有输出"，会不会误以为它成功了？为什么无人化必须看 `subtype`？

- [ ] **T6 安全带② · 权限 + 放开轮次, 让它无人化真修好**：
  ```bash
  claude -p "运行 ./test.sh, 找出并修复 add.sh 里的 bug, 改完再跑一次确认 ./test.sh 打印 PASS。" \
    --allowedTools "Bash,Read,Edit" --max-turns 10 --output-format json | jq '{subtype, result}'
  ./test.sh        # 现在应打印 PASS
  cat add.sh       # 应已把 - 改成 +
  ```
  观察：这次 `subtype` 应是 **`success`**，`test.sh` 变绿——**全程没人点过一次"允许"**，因为 `--allowedTools` 提前授权了它需要的工具。把过程 + 最终 PASS 存 `evidence-autofix.txt`。
  - 进阶体会权限边界：去掉 `--allowedTools` 改用 `--permission-mode dontAsk` 重跑一次同样的 prompt，观察它**因为没有写权限而修不了**（dontAsk 把没授权的动作直接拒绝）。把对比存 `evidence-permission.txt`。一句话：CI 里为什么"就低不就高"地给权限？

- [ ] **T7 安全带③ · 可复现（`--bare`）**：先建一条项目约定，再对比读不读它：
  ```bash
  printf '# 项目约定\n本项目所有 shell 脚本必须以 #!/usr/bin/env bash 开头。\n' > CLAUDE.md
  echo "--- 普通模式(应能复述约定) ---"
  claude -p "本项目 CLAUDE.md 里写了什么约定? 一句话。" --allowedTools "Read"
  echo "--- bare 模式(跳过自动发现, 不读 CLAUDE.md) ---"
  claude --bare -p "本项目 CLAUDE.md 里写了什么约定? 一句话。" --allowedTools "Read"
  ```
  观察：普通模式能复述约定；`--bare` 模式**跳过了对 CLAUDE.md 的自动发现**（除非你显式让它 Read 文件本身，它默认不把 CLAUDE.md 注入上下文）。存 `evidence-bare.txt`，写一句：CI 里为什么要用 `--bare` 求"换台机器结果一样"？

- [ ] **T8 把 loop 嵌进脚本 · 项目级 typo linter**（headless 的"复利"形态）：
  ```bash
  # 制造一个带 typo 的改动
  git add -A && git commit -q -m "init"
  printf 'Anothr typo here.\n' >> notes.txt
  # 写一个 lint 脚本: 把 diff 管道喂给 claude (省掉它自己跑 git 的权限)
  cat > lint.sh <<'EOF'
  #!/usr/bin/env bash
  git diff | claude -p "you are a typo linter. for each typo in this diff, print 'filename: word -> correction' on one line. return nothing else."
  EOF
  chmod +x lint.sh
  ./lint.sh
  ```
  观察：你现在有了一个**可复用、可放进 CI、可 cron 定时跑**的项目级 linter——loop 被"固化"成了一条命令。存 `evidence-lint-script.txt`。一句话：把 diff **管道喂进去**而不是让它自己 `git diff`，在权限上有什么好处？

- [ ] **T9 会话续传（`--resume`）**：
  ```bash
  sid=$(claude -p "记住这个数字: 4242。回一个 ok。" --output-format json | jq -r '.session_id')
  echo "session: $sid"
  claude -p "我刚让你记的数字是多少?" --resume "$sid"      # 应答 4242
  ```
  观察：`--resume` 恢复了上一次的完整上下文。存 `evidence-resume.txt`。

- [ ] **T10（可选 · GitHub Actions 认知，不强制真跑）**：把同一个 headless loop 投到 CI。**真跑需要**：一个 GitHub 仓库 + 仓库 admin + 在交互式 `claude` 里跑 `/install-github-app`（装 App + 配 `ANTHROPIC_API_KEY` secret）。这里只**写出并读懂** workflow，理解"它就是 §CI 把 `claude -p` 钉在仓库事件上"：
  ```bash
  mkdir -p .github/workflows
  cat > .github/workflows/claude.yml <<'EOF'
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
            # 评论里 @claude 即触发(自动检测 interactive); 带 prompt 则 automation 立即跑
            claude_args: "--max-turns 10 --model claude-sonnet-4-6"
  EOF
  ```
  回答（存 `evidence-gha.txt`）：① 这里的 `${{ secrets.ANTHROPIC_API_KEY }}` 为什么不能写成明文 key？② `claude_args` 里的 `--max-turns` 对应本 lab 哪道安全带？③ 它跑在 GitHub runner 上意味着什么（你关机会怎样）？

- [ ] **T11（可选 · Agent SDK，需 `ANTHROPIC_API_KEY`）**：体会"用库自建 loop"。`claude -p` 是 CLI 形状，Agent SDK 让你在自己的进程里调同一套 loop：
  ```bash
  echo "${ANTHROPIC_API_KEY:+set}"      # 应打印 set; 没有就跳过本任务
  npm init -y >/dev/null 2>&1 && npm i @anthropic-ai/claude-agent-sdk >/dev/null 2>&1
  cat > agent.mjs <<'EOF'
  import { query } from "@anthropic-ai/claude-agent-sdk";
  for await (const m of query({
    prompt: "What files are in this directory?",
    options: { allowedTools: ["Bash", "Glob"], maxTurns: 5 }
  })) {
    if (m.type === "result") console.log("subtype:", m.subtype, "| cost:", m.total_cost_usd);
  }
  EOF
  node agent.mjs
  ```
  对比：`query()` **替你跑完了整个 tool loop**（不像裸 Client SDK 要你自己写 `while stop_reason==="tool_use"`）。一句话存 `evidence-sdk.txt`：什么情况下你会从 `claude -p` 升级到 Agent SDK？

- [ ] **T12（可选 · Codex 跨工具体感）**：同一套无人化在 Codex 是 `codex exec "<prompt>"`（进度走 stderr、结果走 stdout）；结构化用 `--output-schema`（对应 CC 的 `--json-schema`）；**权限主旋钮是沙箱** `--sandbox`（默认 **read-only**，CI 才放 `workspace-write` / `danger-full-access`），而不是 CC 的权限模式；可复现用 `--ephemeral` / `--ignore-user-config`。用一句话记下：CC 用"权限模式 + allowedTools"，Codex 用"沙箱级别"——两者都是同一道"权限安全带"的不同拧法。

## 验收 · 出师标准（可自检）
- [ ] `evidence-headless-basic.txt`：`claude -p` 非交互跑了一次并直接返回，能说清它和交互式会话的本质区别。
- [ ] `evidence-pipe.txt`：用管道把 loop 当 typo linter（吃 stdin、吐 stdout）。
- [ ] `evidence-structured.txt`：拿到 `--json-schema` 的 `structured_output`，并能说清无人化为何要结构化输出。
- [ ] `evidence-maxturns-hit.txt`：用 `--max-turns 1` **撞出 `error_max_turns`**，证明"有返回 ≠ 成功"、必须看 `subtype`。
- [ ] `evidence-autofix.txt`：放开轮次 + `--allowedTools` 后 loop **全程无人值守把 test.sh 修绿**（subtype=success）。
- [ ] `evidence-permission.txt`：用 `--permission-mode dontAsk` 复现"权限不够就修不了"，能说清 CI 权限"就低不就高"。
- [ ] `evidence-bare.txt`：对比出 `--bare` 跳过了 CLAUDE.md 自动发现，能说清 CI 为何要它。
- [ ] `evidence-lint-script.txt`：把 loop 固化成可复用的 `lint.sh`，能说清"管道喂 diff"的权限好处。
- [ ] `evidence-resume.txt`：`--resume` 接回上一次上下文。
- [ ] 你能口头说清：headless 是 CI/SDK/事件驱动的共同根、无人化三道安全带（turn 上限 / 权限 / 可复现）、怎么用 `subtype` 判成败。
> 全部打勾（T10–T12 可选）= 通过 LAB-M09-01。回 `进度.md` 把 M09 的 `踩坑回填/出师通过` 更新（按 `START-HERE.md` 写回顺序）。

## 踩坑回填（遇到就记：现象 / 原因 / 解决）
-（留空）

## 主动回忆关卡（合上本文件答）
1. 无人化的"三道安全带"各是什么？在 `claude -p` 里分别用哪个 flag 拧？为什么交互式可以不提前拧、无人化必须提前拧？
2. 为什么"`claude -p` 有输出"不等于"loop 成功"？你用哪个字段判？它有哪几个值？
3. `--bare` 跳过了什么？CI 里为什么推荐它？把 diff 管道喂进去 vs 让 loop 自己 `git diff`，权限上差在哪？

## 延伸阅读（非完成本 lab 所必需）
- SRC-0245 Run Claude Code programmatically · headless（CC）https://code.claude.com/docs/en/headless.md
- SRC-0249 How the agent loop works · SDK（CC）https://code.claude.com/docs/en/agent-sdk/agent-loop.md
- SRC-0205 Claude Code GitHub Actions（CC）https://code.claude.com/docs/en/github-actions.md
- SRC-0248 Agent SDK overview（CC）https://code.claude.com/docs/en/agent-sdk/overview.md
- 配套学习 md：`模块/090-headless-ci.md`（M09）
