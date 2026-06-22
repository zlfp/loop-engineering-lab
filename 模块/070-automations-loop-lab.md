---
id: LAB-M07-01
module: M07
tool: claude-code
type: lab
status: todo
updated: 2026-06-16
source_refs: [SRC-0201, SRC-0202]
required_env: [已安装并登录的 Claude Code（/loop 需 v2.1.72+，/goal 需 v2.1.139+）；本 lab 主线无需任何 API key]
---

# LAB-M07-01 · 用 `/loop` 和 `/goal` 给 loop 装上自动心跳（本地可跑，零外部依赖）

> 本 lab 自包含：只读本文件即可完成，**无需回翻任何学习 md**。
> 主线全程在本机、不需要任何外部账号或密钥。🔒 红线：任何会提交的文件里**绝不**写明文 token/key。

## 目标（Why）
做完你能：(1) 用 **`/loop`** 跑一个会话内**轮询** loop（固定间隔 + Claude 自选间隔两种形态），并会用 `Esc` / `CronList` / `CronDelete` 停它、知道 7 天硬过期；(2) 用 **`/goal`** 跑一个**到可验证条件成立自动停**的 loop，亲眼看到"独立小模型每轮判停 + 自动续轮"；(3) 写出**经得起评估器**的停机条件（理解"评估器只读对话、不跑命令"这一关键限制）；(4) 说清"调度（何时开始）vs 停机（何时收手）是两个正交旋钮"，并能在 routines / Desktop task / `/loop` 间为场景选对调度层 + 配好三道刹车（过期/上限/权限）。

## 真实场景
你常做两类等待：一类是**盯一个还没好的外部状态**（构建、CI、长任务）——这是轮询，用 `/loop`；另一类是**把一件有明确终点的活干到达标**（改到测试全绿、拆文件到都小于某行数）——这是达标，用 `/goal`。本 lab 用两个最小的本地任务分别演练这两个旋钮。

## 内联上下文（做本练习需要知道的最小知识）

**核心心智：loop 的心跳 = 两个正交旋钮**
- **旋钮A（调度/何时开始下一轮）**：时间到（间隔/cron）、事件来（API/GitHub）、或上轮结束即续。
- **旋钮B（停机/何时收手）**：固定次数 / 到期 / 可验证条件成立 / 你按停。
- 混淆两者 = loop 要么永不停（烧钱）、要么停太早（活没干完）。

**`/loop`（会话内轮询，靠时间推动）真语法**
| 你给的 | 例子 | 行为 |
|---|---|---|
| 间隔+prompt | `/loop 5m check the deploy` | 固定 cron 节拍跑你的 prompt |
| 只给 prompt | `/loop check CI and address review comments` | Claude 每轮**自选间隔**（1分钟~1小时，并打印延迟+理由）|
| 只给间隔/都不给 | `/loop` | 跑内置维护 prompt（或 `.claude/loop.md`）|
- 间隔单位 `s/m/h/d`；秒向上取整到分钟；`/loop 20m /some-command` 可每轮重跑一个命令。
- **停**：等待下一轮时按 **`Esc`** 清掉待触发；底层工具 `CronList`（列出，每个任务一个 8 位 ID）/ `CronDelete <id>`（按 ID 删）；也可直接说"取消那个 deploy 检查任务"。
- **限制**：只在 Claude Code **运行且空闲**时触发；关终端/退会话就停；**固定间隔任务 7 天自动过期**（动态自选间隔的也 7 天到期）。

**`/goal`（跑到达标，靠条件推动）真语法**
- `/goal <条件>`：设完**立即开跑**，每轮结束由**默认 Haiku 的小快模型**读对话判断条件成立没——不成立自动再开一轮（并把"为什么没成立"当下一轮指引），成立则自动清除目标。运行时有 `◎ /goal active` 指示。
- **关键限制**：评估器**只读 Claude 已经打到对话里的内容，不自己跑命令、不读文件**。所以条件必须"Claude 的输出能自证"——要让 agent 把测试结果/退出码 surface 到对话里。
- **写好条件三要素**：① 一个可测终态（退出码/测试结果/文件数）；② 明确的验证方式（"`./check.sh` 打印 PASS"）；③ 不可破坏的约束。条件 ≤4000 字符；加 `or stop after N turns` 兜底。
- `/goal`（无参）看状态（条件/耗时/已评估轮数/token/最近判定理由）；`/goal clear`（别名 stop/off/reset/none/cancel）提前清。

**三种调度速记（CC 官方对比，T7 会用到）**
| | Cloud（routines, `/schedule`） | Desktop task | `/loop` |
|---|---|---|---|
| 跑在 | Anthropic 云 | 你的机器 | 你的机器 |
| 机器关机也跑 | 是 | 否 | 否 |
| 需开着会话 | 否 | 否 | **是** |
| 访问本地文件 | 否（fresh clone）| 是 | 是 |
| 触发 | schedule/API/GitHub | schedule | 会话内节拍 |
| 最小间隔 | 1 小时 | 1 分钟 | 1 分钟 |

## 前置与检查命令
```bash
claude --version          # /loop 需 v2.1.72+，/goal 需 v2.1.139+
git --version
```
- 如果 `/loop` 或 `/goal` 提示不可用：先升级 `claude update`；并确认没设 `CLAUDE_CODE_DISABLE_CRON=1`（它会禁用 `/loop` 与 cron 工具）。`/goal` 需要工作区已通过信任对话框（评估器属 hooks 系统）。

## 工作目录
```bash
mkdir -p ~/loop-lab/M07-01 && cd ~/loop-lab/M07-01 && git init
```

## 任务清单（勾选即断点）

- [ ] **T1 造两个最小本地任务**（零依赖，纯 shell）：
  ```bash
  cd ~/loop-lab/M07-01
  # 任务一：模拟"构建完成"——后台 90 秒后写出 build-done.txt（给 /loop 轮询）
  (sleep 90 && echo "BUILD OK $(date)" > build-done.txt) &
  # 任务二：一个会失败的检查（给 /goal 干到通过）——answer.txt 内容须等于 42
  printf '0' > answer.txt
  cat > check.sh <<'EOF'
  #!/usr/bin/env bash
  if [ "$(cat answer.txt 2>/dev/null)" = "42" ]; then echo "PASS"; exit 0
  else echo "FAIL: answer.txt is '$(cat answer.txt 2>/dev/null)', want 42"; exit 1; fi
  EOF
  chmod +x check.sh
  ./check.sh   # 现在应打印 FAIL、退出码非0
  ```

- [ ] **T2 `/loop` 固定间隔（轮询旋钮）**：进 `claude`（工作目录在 `~/loop-lab/M07-01`），发：
  ```text
  /loop 1m 检查当前目录有没有 build-done.txt：有就读出它的内容、告诉我"构建完成"，然后说任务结束；没有就只回一句"还在等构建"
  ```
  观察它每分钟跑一轮；约 90 秒后那次应读到文件并报告完成。把两三轮的输出存 `evidence-loop-fixed.txt`。

- [ ] **T3 `/loop` 自选间隔（动态节拍）**：另起一句（或新场景），**只给 prompt 不给间隔**：
  ```text
  /loop 盯着 build-done.txt 是否出现；出现就汇报并结束，没出现就继续等
  ```
  确认每轮结束 Claude **打印了它选的下次延迟 + 理由**（有动静短等、静默长等）。把含"延迟+理由"的一段存 `evidence-loop-dynamic.txt`。

- [ ] **T4 列出并停掉 loop**：用 `CronList`（或直接问"我有哪些定时任务？"）看到任务的 8 位 ID；等待下一轮时按 **`Esc`** 停一个；用 `CronDelete <id>`（或"取消那个任务"）删另一个。把列表+停掉的证据存 `evidence-stop.txt`。说出一句话：**固定间隔 loop 不手动停会怎样？**（答：跑到 7 天自动过期）。

- [ ] **T5 `/goal` 跑到达标（停机旋钮 + 自动续轮）**：发：
  ```text
  /goal 运行 ./check.sh 并把它的输出贴出来；当它打印 PASS（退出码 0）时目标达成。约束：只允许修改 answer.txt，不准改 check.sh。or stop after 10 turns
  ```
  观察：`◎ /goal active` 指示出现；agent 跨轮改 `answer.txt`→跑 `check.sh`→把输出 surface；**独立小模型每轮判定**，直到 PASS 自动停。跑完 `cat answer.txt` 应是 `42`。把对话里"每轮判定理由 + 最终达成"存 `evidence-goal.txt`。

- [ ] **T6 体会"评估器只读对话"（最容易踩的坑）**：先**故意写个评估器无法验证的条件**：
  ```text
  /goal answer.txt 的内容是 42
  ```
  观察——如果 agent 没把文件内容打到对话里，评估器**无从判断**（它不读文件）。然后 `/goal clear`，改成"**让 agent 自证**"的版本：
  ```text
  /goal 运行 `cat answer.txt` 把内容贴出来，内容显示为 42 即达成
  ```
  对比两者，用一句话写进 `evidence-evaluator.txt`：为什么第二种写法评估器才判得了。

- [ ] **T7 三道刹车 + 选对调度层（不动手，写答案）**：在 `evidence-brakes.txt` 写清：
  1. **过期/上限**：`/loop` 的硬过期是多久？`/goal` 怎么加轮数上限？（提示 T5 的 `or stop after N turns`）
  2. **选层**：下面两个场景各该用 routines / Desktop task / `/loop` 中的哪个，为什么——
     (a) "我笔记本关着，也要每天早 9 点云端 triage 团队的新 PR"；
     (b) "我要每 15 分钟扫一遍**本地**工作目录有没有新日志文件并处理"。
  3. **权限刹车**：为什么无人值守的 routines 要"只给需要的 connector + 默认只 push `claude/` 分支"？

- [ ] **T8（可选 · routines 云端体感，需 claude.ai 订阅 + Claude Code on the web）**：在 `claude` 里 `/schedule daily PR review at 9am`，按引导建一个 daily routine；到 [claude.ai/code/routines](https://claude.ai/code/routines) 看它，体会"fresh clone、connector、push 到 `claude/` 分支、API `/fire` 触发"。**不收紧权限别留着它自动跑。**（无订阅可跳过，T1–T7 已覆盖出师能力。）

- [ ] **T9（可选 · Codex 跨工具体感）**：在 Codex 里用 `/goal <目标>` 设一个目标，观察它**只跟踪、不会自动判停续轮**（对比 CC 的 `/goal` 开箱即自动干到达标）。用一句话记下你会怎么在 Codex 里补上"自动续轮"（提示：thread automation 分钟级 + 把判停写进 prompt）。

## 验收 · 出师标准（可自检）
- [ ] `evidence-loop-fixed.txt`：看得出 `/loop` **按固定间隔多轮运行**且最终检测到 `build-done.txt` 并报告完成。
- [ ] `evidence-loop-dynamic.txt`：看得出**只给 prompt** 时 Claude **每轮自选间隔并打印理由**。
- [ ] `evidence-stop.txt`：演示了用 `Esc` 和 `CronDelete`（或自然语言）**停掉 loop**，并答对"不停会 7 天过期"。
- [ ] `evidence-goal.txt`：`/goal` **跨轮自动干到 `check.sh` 打印 PASS** 才停（`cat answer.txt` = `42`），且过程里看得到每轮判定理由。
- [ ] `evidence-evaluator.txt`：能解释**评估器只读对话、不跑命令/读文件**，以及它对"怎么写条件"的影响。
- [ ] `evidence-brakes.txt`：答对过期/上限、调度选层（a→routines、b→Desktop task）、无人值守的权限刹车。
- [ ] 你能口头说清：**调度 vs 停机两个正交旋钮**、`/loop` vs `/goal` 各靠什么推动/停止、三种调度在"关机/本地文件/开会话"上的差异。
> 全部打勾 = 通过 LAB-M07-01。回 `进度.md` 把 M07 的 `踩坑回填/出师通过` 更新（按 `START-HERE.md` 写回顺序）。

## 踩坑回填（遇到就记：现象 / 原因 / 解决）
-（留空）

## 主动回忆关卡（合上本文件答）
1. `/loop` 和 `/goal` 分别靠什么推动下一轮、靠什么停？各最适合哪类任务？
2. `/goal` 的评估器**不做**什么？这逼你把条件写成什么样？
3. 同一件"每天定时 triage PR"的事，机器**关机也要跑** vs **要读本地未提交改动**，分别该选哪种 CC 调度？为什么？

## 延伸阅读（非完成本 lab 所必需）
- SRC-0201 Run prompts on a schedule（/loop）https://code.claude.com/docs/en/scheduled-tasks.md
- SRC-0202 Keep Claude working toward a goal（/goal）https://code.claude.com/docs/en/goal.md
- SRC-0203 Automate work with routines https://code.claude.com/docs/en/routines.md
- SRC-0204 Desktop scheduled tasks https://code.claude.com/docs/en/desktop-scheduled-tasks.md
