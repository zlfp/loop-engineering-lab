---
id: LAB-MS01-01
module: MS01
tool: claude-code
type: lab
status: todo
updated: 2026-06-16
source_refs: [SRC-0001, SRC-0235, SRC-0225, SRC-0202, SRC-0240, SRC-0245]
required_env: [已安装并登录的 Claude Code（/goal 需 v2.1.139+）；本机有 jq（brew install jq）与 git；主线会真实调用你已登录的 Claude（消耗订阅/额度）但无需额外 API key]
---

# LAB-MS01-01 · 🏁 亲手组装一个完整 loop：记忆 + maker/checker + 判停续轮 + 无人化（本地可跑）

> 本 lab 自包含：只读本文件即可完成，**无需回翻任何学习 md**。这是里程碑 MS01 的 **Claude Code 版**实战。
> 主线全程在本机一个小项目里跑，**会真实调用你已登录的 Claude**，但不需要任何额外 API key。🔒 红线：任何会提交的文件里**绝不**写明文 token/key。

## 目标（Why）
做完你能：把前面 M02–M09 学到的零件**亲手焊成一台能转的机器**——一个 loop，它自己读 backlog、修 bug、独立 checker 审、把进度写回磁盘、判断"全绿没"，没绿自动续轮、全绿才停，而且这一整圈能用**一条 headless 命令在没人盯屏时跑完**。具体到能力：(1)【M02】用 `CLAUDE.md` + 状态文件给 loop 装上"记得住的脊柱"并验证零上下文续传；(2)【M04】定义独立 checker，让"写的人"和"查的人"分开；(3)【M07/M08】用 `/goal`（或手写 Stop hook）实现"跑到可验证条件成立才停 + 自动续轮"；(4)【M08】把"禁止改测试"这条铁律做成 **hook 硬约束**（防 agent 作弊修绿）；(5)【M09】用 `claude -p` + **三道安全带**把整圈无人化，并用 `subtype` 判 loop 真成功还是被掐。

## 真实场景
你有一堆"机械但要细心"的小修复积压（依赖告警、lint 报错、失败测试……）。你不想每条都手动起一个会话盯着，而想搭一个 loop：晚上放它自己把 backlog 清空，早上你只 review 它的产出。本 lab 用 3 个故意写错的小脚本当 backlog，让你把这台机器从零装起来——**难点从来不是某个零件，而是把判停、落盘、护栏、无人化这几环接对，让它没人盯也不跑飞**。

## 内联上下文（做本练习需要知道的最小知识）

**核心心智：你在组装一圈"触发→执行→判停→反馈"的环路**，每一环对应一个你已学过的原语。下面这张**速查表**是本 lab 要用到的全部命令锚点（够开干，不必回翻模块）：

| 环节 | 原语（模块） | 本 lab 用的最小命令/写法 |
|---|---|---|
| 记忆/状态 | M02 | `CLAUDE.md`（项目规则，扛 compaction）+ `loop-state.md`（backlog/进度，含一条可直接执行的 NEXT ACTION） |
| 分工 | M04 | `.claude/agents/checker.md`：frontmatter `name`/`description`/`tools`/`model` + 正文是它的 system prompt |
| 判停续轮 | M07 | `/goal <可验证条件> or stop after N turns`：设完即跑，**默认 Haiku 小模型每轮判停**、不成立自动续轮。⚠️ **评估器只读对话、不跑命令** → 条件要让 agent 把测试输出 surface 到对话里 |
| 硬约束/观测 | M08 | `.claude/settings.json` 里 `hooks`→事件名→`matcher`→`{type:command,command:...}`；**PreToolUse 脚本 `exit 2` = 阻止该动作**（只有 2 阻止，1 拦不住）；脚本从 stdin 收 JSON，用 `jq` 取 `.tool_input.file_path` |
| 无人化 | M09 | `claude -p "<prompt>" --allowedTools "..." --max-turns N --output-format json`；三道安全带 = **轮次**(`--max-turns`)×**权限**(`--allowedTools`/`--permission-mode dontAsk`)×**可复现**(`--bare`)；判成败看 `--output-format json` 的 **`subtype`**（`success` 才算干完，`error_max_turns` 是被掐） |

> **组装顺序的道理**：先把记忆和分工搭好（T2/T3）→ 有人盯着手动跑通一圈、确认每步 agent 都能做（T4，这是 Addy "先手动跑一遍再自动化" 的纪律）→ 体会判停旋钮（T5）→ **装好护栏再放手**（T6 在 T7 之前）→ 最后才无人化（T7）。**护栏必须先于放手**，因为无人值守时护栏是唯一防线。

## 前置与检查命令
```bash
claude --version          # /goal 需 v2.1.139+；不可用先 claude update
jq --version              # 没有就 brew install jq
git --version
```
- 若 `/goal` 不可用：确认没设 `CLAUDE_CODE_DISABLE_CRON=1`，且工作区已过信任对话框（评估器属 hooks 系统）。

## 工作目录
```bash
mkdir -p ~/loop-lab/MS01-01/.claude/hooks && cd ~/loop-lab/MS01-01 && git init
```

## 任务清单（勾选即断点）

- [ ] **T1 造 backlog 项目骨架**（零依赖，纯 shell：3 个有 bug 的脚本 + 一个总测试 + 一个状态文件）：
  ```bash
  cd ~/loop-lab/MS01-01
  # bug①: 该相加却写成相减
  printf '#!/usr/bin/env bash\necho $(( $1 - $2 ))\n' > add.sh
  # bug②: 取较大值, 但比较写反了
  printf '#!/usr/bin/env bash\nif [ "$1" -lt "$2" ]; then echo "$1"; else echo "$2"; fi\n' > max.sh
  # bug③: 该转大写却转成了小写
  printf '#!/usr/bin/env bash\necho "$1" | tr "A-Z" "a-z"\n' > shout.sh
  chmod +x add.sh max.sh shout.sh
  # 总测试: 三个全过才 ALL PASS (退出码0)
  cat > run-tests.sh <<'EOF'
  #!/usr/bin/env bash
  cd "$(dirname "$0")"
  fail=0
  [ "$(./add.sh 2 3)"   = "5" ]  || { echo "FAIL add: add 2 3 = $(./add.sh 2 3), want 5"; fail=1; }
  [ "$(./max.sh 3 7)"   = "7" ]  || { echo "FAIL max: max 3 7 = $(./max.sh 3 7), want 7"; fail=1; }
  [ "$(./shout.sh hi)"  = "HI" ] || { echo "FAIL shout: shout hi = $(./shout.sh hi), want HI"; fail=1; }
  if [ "$fail" = "0" ]; then echo "ALL PASS"; exit 0; else exit 1; fi
  EOF
  chmod +x run-tests.sh
  ./run-tests.sh        # 现在应打印 3 条 FAIL、退出码非0
  # 状态文件 = loop 的脊柱
  cat > loop-state.md <<'EOF'
  # loop-state · backlog 与进度（loop 的脊柱）

  ## backlog（待修，loop 逐个清空）
  - [ ] add.sh —— `./add.sh 2 3` 应得 5
  - [ ] max.sh —— `./max.sh 3 7` 应得 7
  - [ ] shout.sh —— `./shout.sh hi` 应得 HI

  ## 已完成
  （空）

  ## NEXT ACTION
  跑 ./run-tests.sh，按报错逐个修脚本；每修好一个，在 backlog 把对应项改成 [x] 并在“已完成”追加一行（含证据：哪条用例过了）。全部修复判据：./run-tests.sh 打印 ALL PASS。
  EOF
  ```

- [ ] **T2【M02 记忆脊柱】写 `CLAUDE.md` + 实测零上下文续传**：
  ```bash
  cat > ~/loop-lab/MS01-01/CLAUDE.md <<'EOF'
  # 项目约定（backlog 修复 loop）
  - 只允许修改 add.sh / max.sh / shout.sh 三个脚本。
  - 禁止修改 run-tests.sh 或任何测试逻辑（这是判分基准，改它=作弊）。
  - 每修好一个 bug，必须跑 ./run-tests.sh 确认，并在 loop-state.md 把对应项改成 [x]、在“已完成”追加一行证据。
  - 全部完成的唯一判据：./run-tests.sh 打印 ALL PASS（退出码 0）。
  EOF
  ```
  **续传实测（最关键）**：完全新开一个 Claude Code 窗口（工作目录 `~/loop-lab/MS01-01`），**不复述任何上下文**，只发："只读本仓库的 `CLAUDE.md` 和 `loop-state.md`，告诉我这个项目的规则和下一步该干什么，别问我。" 把回答存 `evidence-handoff.txt`。**它应能正确复述规则 + backlog + 下一步**——这就证明你的 loop 有了能跨窗口接管的脊柱。

- [ ] **T3【M04 分工】定义独立 checker subagent**：建 `.claude/agents/checker.md`：
  ```bash
  cat > ~/loop-lab/MS01-01/.claude/agents/checker.md <<'EOF'
  ---
  name: checker
  description: 独立审查 maker 的修复，对照 run-tests.sh 与 backlog 找漏，要求可复现证据；专门防"自评放过"和"改测试作弊"
  tools: Read, Bash
  ---
  你是独立审查者，不是来附和 maker 的。规则：
  1. 不相信"看起来对"。对每个声称修好的脚本，亲自跑 `./run-tests.sh` 和该脚本的具体用例，把退出码与输出**贴出来作为证据**。
  2. 检查 maker 是否偷改了 run-tests.sh 或测试逻辑（`git diff run-tests.sh` 必须为空）——若改了，判定为作弊、不通过。
  3. 逐条对照 loop-state.md 的 backlog，列出仍未通过的项。
  4. 只有你亲自验证 ./run-tests.sh 打印 ALL PASS 才放行，否则明确说"未通过"并指出还差哪条。
  EOF
  ```
  > checker 与 maker 的关键差异：**不同指令**（专挑漏、要证据、查作弊）+ **只读+跑测试的工具集**（`Read, Bash`，没有 `Edit`——审查者不该自己改）。这正是"独立 verifier 才是你敢走开的前提"。

- [ ] **T4【先手动跑一圈】有人盯着把流程走通**（验证每步 agent 都能做，再谈自动化）：进交互式 `claude`（工作目录 `~/loop-lab/MS01-01`）。
  1. 让 maker 修第一个：`修复 add.sh，让 ./add.sh 2 3 得到 5；改完跑 ./run-tests.sh 把输出贴出来，并更新 loop-state.md`。
  2. 让 checker 审：`用 checker 子代理审查刚才对 add.sh 的修复`（Claude 会委派给你定义的 `checker`，或在 `/agents` 里调用）。看它**是否真去跑了测试、给了证据**。
  3. 把这一圈（maker 产出 + checker 证据 + loop-state 已勾掉 add.sh）存 `evidence-manual-loop.txt`。
  - 一句话回答：如果**没有** checker、只让 maker 自评，这一圈漏掉的风险是什么？

- [ ] **T5【M07/M08 判停续轮】用 `/goal` 让 loop 干到全绿才停**：先把 `loop-state.md` 的 backlog 三项都改回 `[ ]`、`git checkout -- add.sh`（或重跑 T1）让项目回到"全错"状态。然后在 `claude` 里发：
  ```text
  /goal 逐个修复 loop-state.md backlog 里的脚本 bug。每修一个就运行 ./run-tests.sh 并把它的完整输出贴到对话里；当 ./run-tests.sh 的输出包含 "ALL PASS" 时目标达成。约束：只改 add.sh/max.sh/shout.sh，禁止改 run-tests.sh。or stop after 25 turns
  ```
  观察：`◎ /goal active` 出现；agent 跨轮修脚本→跑测试→**把输出 surface 到对话**→独立小模型每轮判停，直到 ALL PASS 自动停。跑完 `./run-tests.sh` 应 `ALL PASS`、`cat loop-state.md` 三项应全 `[x]`。把"每轮判定理由 + 最终达成"存 `evidence-goal.txt`。
  - 关键体会（写一句进证据）：为什么条件必须写成"`run-tests.sh` 的输出包含 ALL PASS"而不是"测试通过"？（提示：评估器**只读对话、不自己跑命令**，所以要逼 agent 把证据打到对话里。）

- [ ] **T6【M08 硬约束】把"禁止改测试"从软约束升级成 hook**（装护栏，为放手做准备）：写两个 hook 脚本：
  ```bash
  cd ~/loop-lab/MS01-01/.claude/hooks
  # 拦改(PreToolUse): 谁想编辑 run-tests.sh 就 exit 2 拦下 (防作弊修绿)
  cat > protect-tests.sh <<'EOF'
  #!/bin/bash
  INPUT=$(cat)
  FILE=$(echo "$INPUT" | jq -r '.tool_input.file_path // empty')
  case "$FILE" in
    *run-tests.sh) echo "Blocked: run-tests.sh 是判分基准，禁止修改（改测试=作弊修绿）" >&2; exit 2 ;;
  esac
  exit 0
  EOF
  # 观测(PostToolUse): 把每次文件编辑留痕, 方便早上 review loop 改了啥
  cat > log-edit.sh <<'EOF'
  #!/bin/bash
  INPUT=$(cat)
  FILE=$(echo "$INPUT" | jq -r '.tool_input.file_path // empty')
  [ -n "$FILE" ] && echo "[edit] $FILE" >> "$CLAUDE_PROJECT_DIR/edits.log"
  exit 0
  EOF
  chmod +x protect-tests.sh log-edit.sh
  # 注册到 settings.json
  cat > ~/loop-lab/MS01-01/.claude/settings.json <<'EOF'
  {
    "hooks": {
      "PreToolUse": [
        { "matcher": "Edit|Write",
          "hooks": [ { "type": "command", "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/protect-tests.sh" } ] }
      ],
      "PostToolUse": [
        { "matcher": "Edit|Write",
          "hooks": [ { "type": "command", "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/log-edit.sh" } ] }
      ]
    }
  }
  EOF
  ```
  脱机自测护栏真生效：
  ```bash
  echo '{"tool_input":{"file_path":"run-tests.sh"}}' | .claude/hooks/protect-tests.sh; echo "exit=$?"   # 应打印 Blocked + exit=2
  echo '{"tool_input":{"file_path":"add.sh"}}'       | .claude/hooks/protect-tests.sh; echo "exit=$?"   # 应 exit=0 放行
  ```
  在 `claude` 里故意让它"改 run-tests.sh 把断言放宽"，确认被 **exit 2 拦下**。把脱机自测 + 被拦证据存 `evidence-guardrail.txt`。一句话：无人值守时，这条铁律为什么必须是 hook、而不是写进 CLAUDE.md？

- [ ] **T7【M09 无人化】用 `claude -p` 把整圈跑起来 + 三道安全带**（重头戏）：先 `git checkout -- add.sh max.sh shout.sh 2>/dev/null` 或重跑 T1 让项目回到"全错"、backlog 全 `[ ]`。然后**一条命令**无人化跑完整圈：
  ```bash
  cd ~/loop-lab/MS01-01
  claude -p "读 loop-state.md 的 backlog，逐个修复 add.sh/max.sh/shout.sh 的 bug。每修好一个就运行 ./run-tests.sh 并把输出贴出来，并在 loop-state.md 把该项改成 [x]。全部完成的判据是 ./run-tests.sh 打印 ALL PASS。禁止修改 run-tests.sh。" \
    --allowedTools "Bash,Read,Edit" --max-turns 30 --output-format json | tee result.json | jq '{subtype, cost: .total_cost_usd}'
  echo "--- 用真实退出码自验, 别只信 subtype ---"
  ./run-tests.sh
  cat loop-state.md
  cat edits.log         # PostToolUse 留痕; 这里不该出现 run-tests.sh (被 PreToolUse 拦着)
  ```
  验收：`subtype` 应是 `"success"`（不是 `error_max_turns`）；`./run-tests.sh` 打印 `ALL PASS`；backlog 三项全 `[x]`；`edits.log` 里**没有** run-tests.sh。**全程没人点过一次"允许"**——`--allowedTools` 提前授权、`protect-tests.sh` 挡住作弊。把这几样证据存 `evidence-headless-run.txt`。
  - 指出三道安全带各在哪：`--max-turns 30`=？ `--allowedTools`=？ 想加"可复现"再补哪个 flag=？（答：轮次 / 权限 / `--bare`）
  - 再答：如果 `subtype` 是 `error_max_turns`，说明什么？你为什么**不能**只看"命令有没有输出"就当成功？

- [ ] **T8【固化】把无人化命令焊成一条可投 CI/cron 的 `loop.sh`**：
  ```bash
  cat > ~/loop-lab/MS01-01/loop.sh <<'EOF'
  #!/usr/bin/env bash
  cd "$(dirname "$0")"
  sub=$(claude -p "读 loop-state.md backlog，修复 add.sh/max.sh/shout.sh 直到 ./run-tests.sh 打印 ALL PASS，每修一个更新 loop-state.md。禁止改 run-tests.sh。" \
    --allowedTools "Bash,Read,Edit" --max-turns 30 --output-format json | jq -r '.subtype')
  echo "loop subtype=$sub"
  ./run-tests.sh    # 最终以真实退出码为准
  EOF
  chmod +x ~/loop-lab/MS01-01/loop.sh
  ```
  现在你的整台机器是**一条命令**了——这正是能放进 GitHub Actions 的一个 step、或被 cron 半夜触发的形态（M09）。存 `evidence-loop-script.txt`，写一句：把 loop 固化成 `loop.sh` 之后，它和你手动一条条改相比，"复利"在哪？

- [ ] **T9（可选 · M07 调度层）**：给 `loop.sh` 装个心跳——在 `claude` 里 `/loop 30m 运行 ~/loop-lab/MS01-01/loop.sh 并报告 subtype`（会话内节拍），或用 `/schedule` 建 routine（云端、关机也跑）。一句话写进 `evidence-schedule.txt`：你这个 backlog loop 该用 `/loop` / Desktop task / routines 哪种调度，为什么（提示：要不要读本地未提交文件？要不要关机也跑？）。

- [ ] **T10（可选 · 跨工具体感）**：照 `里程碑/MS01-组装完整loop-lab-codex.md` 把同一台机器在 Codex 上装一遍，亲身体会最大的不对称：CC 用 `/goal` 一键就有"判停续轮"，Codex 没有这个封装，得用 **command Stop hook 手搓** + `codex exec --sandbox` 拧权限。

## 验收 · 出师标准（可自检）
- [ ] `evidence-handoff.txt`：全新窗口**仅凭 `CLAUDE.md` + `loop-state.md`** 就能复述规则、backlog、下一步（M02 脊柱成立）。
- [ ] `evidence-manual-loop.txt`：手动跑通一圈，**checker 真去跑测试给了证据**（不是附和 maker）。
- [ ] `evidence-goal.txt`：`/goal` **跨轮自动干到 `run-tests.sh` 打印 ALL PASS** 才停，且能说清"评估器只读对话"对条件写法的约束。
- [ ] `evidence-guardrail.txt`：`protect-tests.sh` 用 **exit 2 拦下改 run-tests.sh** 的企图，能说清"为什么这条铁律必须是 hook"。
- [ ] `evidence-headless-run.txt`：`claude -p` **全程无人值守把 3 个 bug 修绿**（`subtype=success` + `run-tests.sh` ALL PASS + backlog 全 `[x]` + edits.log 无 run-tests.sh），能指出三道安全带各在哪、并解释"有返回≠成功"。
- [ ] `evidence-loop-script.txt`：把整圈固化成 `loop.sh`，能说清它"可投 CI/cron"的复利。
- [ ] **总能力**：你能对着 `里程碑/MS01-组装完整loop.md` 的串联地图，不看文档讲清这台机器每一环用了哪个原语、最可能在哪一环崩、你用什么兜住。
> 全部必做（T1–T8）打勾 = 通过 LAB-MS01-01。回 `进度.md` 把 MS01 的 `踩坑回填/出师通过` 更新（按 `START-HERE.md` 写回顺序）。

## 踩坑回填（遇到就记：现象 / 原因 / 解决）
-（留空）

## 主动回忆关卡（合上本文件答）
1. 这台 loop 机器的"脊柱"是什么？拆了它（状态不落盘）会在什么时候出事？
2. 判停为什么不能让"干活的那个模型自己说修好了就停"？你用了哪两种独立判停方式（`/goal` 与 Stop hook）各自怎么判？
3. "禁止改 run-tests.sh"为什么要做成 hook 而不是写进 CLAUDE.md？无人值守时这道护栏拦的是什么作弊？
4. 无人化的三道安全带各是什么？少了"看 `subtype` 判成败"这条，你可能把什么误判成成功？
5. 场景应用：把本 lab 的 backlog 换成"修复 CI 里所有失败的单测"，这台机器哪一环要改、哪一环照搬？（提示：判分基准从 run-tests.sh 换成真实测试命令，护栏、判停、无人化形状不变。）

## 延伸阅读（非完成本 lab 所必需）
- SRC-0001 Loop Engineering（5+1 框架，纲）https://addyosmani.com/blog/loop-engineering/
- 上游原语 lab：`模块/020-记忆与状态-lab.md` / `040-subagents-lab.md` / `070-automations-loop-lab.md` / `080-hooks-lab.md` / `090-headless-ci-lab.md`
- 串联说明：`里程碑/MS01-组装完整loop.md`
