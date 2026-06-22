---
id: LAB-M07-01-codex
module: M07
tool: codex
type: lab
status: todo
updated: 2026-06-16
source_refs: [SRC-0101, SRC-0107]
required_env: [已安装并登录的 Codex；本 lab 主线无需任何 API key]
---

# LAB-M07-01-codex · 用 Codex Automations 给 loop 装上心跳 + 看清 `/goal` 的真实边界（本地可跑）

> 本 lab 自包含：只读本文件即可完成，**无需回翻任何学习 md**。这是 `LAB-M07-01`（Claude Code 版）的 **Codex 版**，独立可做。
> 主线全程在本机、不需要任何外部账号或密钥。🔒 红线：任何会提交的文件里**绝不**写明文 token/key。

## 目标（Why）
做完你能：(1) 建一个 Codex **Automation** 做定时**发现 + triage**，理解"**有发现进 Triage inbox、无发现自动归档**"这套静默默认；(2) 用 **thread automation 的分钟级间隔**做会话内**轮询** loop（这是 Codex 版的"活跃 loop"，对应 CC 的 `/loop`）；(3) 用 Codex 的 **sandbox 模式**（read-only / workspace-write / full access）给自动 loop 装权限刹车；(4) 亲手验证 Codex **`/goal` 只是目标跟踪、没有内置"自动判停续轮"**，并会用"thread automation + 把判停写进 prompt"补上这层；(5) 在 automation 里用 `$skill-name` 调技能。

## 真实场景
你想让 Codex 每天自动扫一遍最近提交、只在发现问题时才打扰你（triage）；以及把一件有明确终点的活（改到某检查通过）尽量自动地干完。本 lab 用最小本地任务分别演练 Codex 的"调度心跳"和"停机"两件事，并诚实标出 Codex 在"自动续轮"上的边界。

## 内联上下文（做本练习需要知道的最小知识）

**核心心智：loop 的心跳 = 两个正交旋钮**
- **旋钮A（何时开始下一轮）**：时间到（间隔/cron）、事件、或上轮结束即续。
- **旋钮B（何时收手）**：固定次数 / 到期 / 可验证条件成立 / 你按停。

**Codex Automations（调度主力）**
- 后台跑重复任务：定时跑一个 prompt，**有发现 → 进 Triage inbox；无发现 → 自动归档**（默认静默，只在有料时打扰你）。
- **三种范围**：standalone（独立）/ project-scoped（绑项目，需本机开机 + Codex 在跑）/ **thread automation**（挂当前线程，**支持分钟级间隔** = 会话内活跃轮询，对应 CC `/loop`）。
- **日程**：内置 daily / weekly，或自定义 **cron**。
- **环境**：git 仓可选本地项目目录或独立 **worktree**（隔离未完成的改动）；非版本控制项目直接在项目目录跑；可选模型 + reasoning effort。
- **在 automation 里调 skill**：prompt 里用 **`$skill-name`**（如 `$recent-code-bugfix`）。
- **sandbox 模式（权限刹车）**：**read-only**（一改文件/联网就失败）/ **workspace-write**（只能改工作区）/ **full access**（可改文件、跑命令、联网且不问，"elevated risk"）。管理员可用 `requirements.toml` 强制。

**Codex `/goal`（注意：和 CC 的 `/goal` 不是一回事）**
- `/goal <objective>`：给当前线程设持久目标供 Codex 跟踪；`/goal pause` / `/goal resume` / `/goal clear`；上限 4000 字符。
- ⚠️ **诚实边界**：Codex 官方明说**没有内置的 loop-until-success / 自主迭代命令，`/goal` 是最接近的持久任务跟踪机制**。也就是"每轮自动判停 + 自动开下一轮"这层 Codex **不**自带——要你用 thread automation 分钟级重跑 + 把判停逻辑写进 prompt/skill（或 hooks）来补。
- 配套命令：`/plan`（先出策略）、`/approve`（对被自动审查拦下的动作放行一次重试）、`/status`（看模型/审批策略/可写根/剩余 token）、`/diff`、`/fork`。

## 前置与检查命令
```bash
codex --version
git --version
```
- 不确定某菜单/字段叫什么时，以你本机 Codex app/CLI 当前界面为准（automation 的具体入口随版本演进；本 lab 的命令级内容 `$skill` / sandbox 模式名 / `/goal` 子命令是稳定的）。

## 工作目录
```bash
mkdir -p ~/loop-lab/M07-01-codex && cd ~/loop-lab/M07-01-codex && git init
```

## 任务清单（勾选即断点）

- [ ] **T1 造两个最小本地任务**（零依赖，纯 shell）：
  ```bash
  cd ~/loop-lab/M07-01-codex
  # 任务一：给"发现+triage"automation 用——一个偶尔出现的"问题文件"
  printf 'all good\n' > status.log
  # 任务二：给"干到达标"用——check.sh 要求 answer.txt 内容等于 42
  printf '0' > answer.txt
  cat > check.sh <<'EOF'
  #!/usr/bin/env bash
  if [ "$(cat answer.txt 2>/dev/null)" = "42" ]; then echo "PASS"; exit 0
  else echo "FAIL: answer.txt is '$(cat answer.txt 2>/dev/null)', want 42"; exit 1; fi
  EOF
  chmod +x check.sh
  ./check.sh   # 现在应打印 FAIL
  ```

- [ ] **T2 建一个 Automation 做"发现 + triage"**：在 Codex app 的 **Automations** 区新建一个（范围选 standalone 或 project-scoped，绑到 `~/loop-lab/M07-01-codex`），prompt 例如：
  ```text
  扫描当前项目里的 status.log。只有当它包含 "ERROR" 时，才报告一条"发现问题"并给出修复建议；否则不要报告任何东西（让本次运行被归档）。
  ```
  日程先选可快速触发的（或手动 Run）。先在 `status.log` 是 "all good" 时跑一次 → 应**无发现、自动归档**；再 `echo "ERROR: disk full" >> status.log` 后跑一次 → 应**有发现、进 Triage inbox**。把两次结果（inbox 里的条目 vs 被归档）存 `evidence-automation-triage.txt`。

- [ ] **T3 thread automation 分钟级轮询（对应 CC `/loop`）**：在一个线程里建一个 **thread automation**、设**分钟级间隔**，prompt 例如"检查 status.log 末尾有没有新 ERROR，有就报告、没有就静默"。观察它**按分钟重跑**。把两三轮证据存 `evidence-thread-loop.txt`。说出一句：这对应 CC 的哪个命令？（答：`/loop`）

- [ ] **T4 sandbox 模式 = 权限刹车**：把某个 automation 的 sandbox 设为 **read-only**，让它的 prompt 里要求"往 answer.txt 写入 42"，触发后观察它**因 read-only 而无法写文件**；再改成 **workspace-write** 让它成功。把对比存 `evidence-sandbox.txt`，并写一句：哪种会写的自动 loop 该默认用哪种模式、为什么 full access 要慎用。

- [ ] **T5 看清 `/goal` 的真实边界（本模块最该记的差异）**：在一个 Codex 线程里 `/goal 让 ./check.sh 打印 PASS（只改 answer.txt）`。观察：它**跟踪**这个目标，但**不会**像 CC 那样"每轮自动判停 + 自动开下一轮干到 PASS"——你得继续推动 / 它把目标当上下文参考。`/goal pause` / `/goal resume` / `/goal clear` 各试一下。把你观察到的"跟踪 ≠ 自动续轮"存 `evidence-goal-codex.txt`。

- [ ] **T6 自己补上"自动续轮"**：用 T3 的 **thread automation 分钟级** + 一个**把判停写进 prompt** 的写法补齐 Codex 缺的闭环，例如：
  ```text
  每次运行：跑 ./check.sh 并贴出输出。若打印 FAIL，则只修改 answer.txt 让它通过；若已 PASS，就报告"目标达成"并建议停止这个 automation。只改 answer.txt，不改 check.sh。
  ```
  跑到 `cat answer.txt` 变成 `42`、check.sh 打印 PASS。把过程存 `evidence-codex-loop-to-done.txt`。体会：**CC 把这套做成了 `/goal` 一键，Codex 要你用 automation + prompt 手搓。**

- [ ] **T7（可选）在 automation 里调 skill**：若你已装/写过一个 skill，在某 automation 的 prompt 里用 `$skill-name` 触发它（如 `$recent-code-bugfix` + "检查我过去 24h 的提交"），体会"自动 loop 里也能复用固化技能"。

- [ ] **T8（可选 · CC 跨工具体感）**：在 Claude Code 里发一行 `/goal 让 ./check.sh 打印 PASS（只改 answer.txt）or stop after 10 turns`，亲眼对比 CC 的 `/goal` **开箱即自动干到达标**（独立小模型每轮判停 + 自动续轮），和 Codex 需要手搓的差别。

## 验收 · 出师标准（可自检）
- [ ] `evidence-automation-triage.txt`：演示了同一个 automation 在"无问题→自动归档"和"有问题→进 Triage inbox"两种结果。
- [ ] `evidence-thread-loop.txt`：thread automation **按分钟级间隔多轮运行**，并指出它对应 CC 的 `/loop`。
- [ ] `evidence-sandbox.txt`：演示了 read-only **挡住写操作** vs workspace-write 放行，并说清"会写的自动 loop 默认用哪种、full access 为何慎用"。
- [ ] `evidence-goal-codex.txt`：能说清 Codex `/goal` 是**目标跟踪、无自动判停续轮**（与 CC `/goal` 的关键差异）。
- [ ] `evidence-codex-loop-to-done.txt`：用 automation + prompt 把活**自动干到 check.sh 打印 PASS**（手搓出 CC `/goal` 的等效闭环）。
- [ ] 你能口头说清：Automations 的三种范围 / triage 归档逻辑 / 三种 sandbox 模式 / Codex `/goal` 相对 CC 的差异与变通。
> 全部打勾 = 通过 LAB-M07-01-codex。回 `进度.md` 的「Codex 伴随 lab 进度」标记完成（按 `START-HERE.md` 写回顺序）。

## 踩坑回填（遇到就记：现象 / 原因 / 解决）
-（留空）

## 主动回忆关卡（合上本文件答）
1. Codex Automation 的"停机/不打扰"哲学是什么？无发现的运行会怎样？
2. 三种 sandbox 模式分别意味着什么？一个会写文件、会联网的自动 loop 你默认给哪种、为什么？
3. Codex 的 `/goal` 和 CC 的 `/goal` 最大差异是什么？要在 Codex 里实现"跑到 check.sh 通过自动停"，你会怎么拼？

## 延伸阅读（非完成本 lab 所必需）
- SRC-0101 Automations（Codex app）https://developers.openai.com/codex/app/automations
- SRC-0107 Slash commands（Codex CLI，含 `/goal`）https://developers.openai.com/codex/cli/slash-commands
- SRC-0201 Run prompts on a schedule（/loop, CC，对比）https://code.claude.com/docs/en/scheduled-tasks.md
- SRC-0202 Keep Claude working toward a goal（/goal, CC，对比）https://code.claude.com/docs/en/goal.md
