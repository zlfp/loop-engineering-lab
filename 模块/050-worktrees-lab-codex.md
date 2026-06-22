---
id: LAB-M05-01-codex
module: M05
tool: codex
type: lab
status: todo
updated: 2026-06-16
source_refs: [SRC-0110, SRC-0210, SRC-0006]
required_env: [已安装并登录的 Codex（CLI 或 app）]
---

# LAB-M05-01-codex · 用 Codex 在两个并行 worktree 里干活，验证"互不踩文件"与取回方式

> 本 lab 自包含：只读本文件即可完成，**无需回翻任何学习 md**。这是 `LAB-M05-01`（Claude Code 版）的 **Codex 版**，独立可做。
> 🔒 红线：任何文件里**绝不**写 API key / token / 密码。

## 目标（Why）
做完你能：(1) 用 `git worktree` 真命令把一个仓库切成**多个独立工作目录**，让两个 Codex 实例并行干活互不踩文件；(2) **亲手验证**隔离边界——在 worktree A 改文件，worktree B 看不到；(3) 搞清 **Codex 的 worktree 是 app 功能**（thread composer 选 "Worktree"），CLI 走底层 git worktree + 在目录里起 `codex`；(4) 会用 Codex 的 **Handoff / "Create branch here"** 把工作取回/合并；(5) 想清楚"我该开几个并行"——按 review 带宽，不按工具上限。

## 真实场景
你想**同时**让一个 Codex agent 加功能、另一个修 bug。它们改的是同一个仓库——不隔离就会互相覆盖文件、抢同一个分支。你给每个 agent 一块独立 worktree 地盘，跑完再逐个 review、用 Handoff 取回合并。

## 内联上下文（做本练习需要知道的最小知识）
- **git worktree = 一个仓库切出的独立工作目录**：有自己的文件、自己 check out 的分支，但**共享同一份 `.git` 历史和 remote**。在一个 worktree 改文件，另一个完全看不到。这就是"同仓并行不打架"的物理基础。
- **底层真命令（跨工具通用，Codex 也在这些目录里跑）**：
  - `git worktree add <路径> -b <新分支>` —— 在新分支上建一个 worktree
  - `git worktree add <路径> <已有分支>` —— 基于已有分支建
  - `git worktree list` —— 列出所有 worktree 及各自分支
  - `git worktree remove <路径>` —— 删除（带未提交改动时加 `--force`）
- **硬约束**：git **只允许一个分支同时在一处 check out**。在两个 worktree 都想 check out 同一个分支会报 "branch ... is already checked out"。
- **全新 checkout 不含 untracked 文件**：新 worktree 里没有 `.env`、`node_modules` 等被 gitignore 的东西，所以"主目录能跑、worktree 里跑不起来"很正常——要在每个 worktree **各自初始化环境**（Codex 在哪个 worktree 干活，就在哪个 worktree 先 setup）。
- **Codex 怎么用 worktree**（SRC-0110）：
  - **app（原生方式）**：在 thread composer 里选 **"Worktree"** + 一个**起始分支**起 thread；托管 worktree 建在 **`$CODEX_HOME/worktrees`**，处于 **detached HEAD** 状态；系统默认**保留最近 15 个**，超限自动删（保留 snapshots）。
  - **automations**：定时任务跑在**专用 background worktree** 上，不碰你正在进行的工作。
  - **取回 / 合并（Handoff）**：用 **Handoff** 把一个 thread **移到 Local**，在你常用 IDE 里检查、测试；或用 **"Create branch here"** 建一个永久分支去开 PR。
  - **⚠️ CLI 没有 CC 那种 `--worktree` 一键 flag**：CC 有 `claude --worktree <name>` 直接建+进 worktree；Codex CLI 这边的做法是**用上面的 git worktree 命令建目录，再 `cd` 进去启动 `codex`**。两者最终都是 git worktree，差别只在"谁帮你建"。
- **为什么不无脑多开**：worktree 隔离的是**机械冲突**；所有产出最终都得穿过**你这一个串行的 review 门**。并行数应按你的 review 速率定，不是按能开几个——"Scale fleet to review rate, not the UI."（SRC-0006）

## 前置与检查命令
```bash
git --version
codex --version    # 用 CLI；或用 Codex app（走 thread composer）
```
- `required_env`：git 隔离部分无需任何密钥；T3/T5 在 worktree 里起 Codex 干活时需要已登录的 Codex。

## 工作目录
一个**临时测试仓**（推荐，零风险）：`~/loop-lab/M05-01-codex/`。evidence 放该工作目录。
```bash
mkdir -p ~/loop-lab/M05-01-codex && cd ~/loop-lab/M05-01-codex
git init && git commit --allow-empty -m "init"
printf "v1\n" > app.txt && git add app.txt && git commit -m "add app.txt"
```

## 任务清单（勾选即断点）
- [ ] **T1 准备主仓**：在 `~/loop-lab/M05-01-codex/` 建好仓库与 `app.txt`（见上"工作目录"）。`git worktree list` 此时应只有一条（主 checkout）。
- [ ] **T2 开两个并行 worktree（真命令）**：
  ```bash
  git worktree add ../M05-01-codex-feat -b feature-a    # Codex agent-1 的地盘
  git worktree add ../M05-01-codex-bug  -b bugfix-b     # Codex agent-2 的地盘
  git worktree list                                     # 应看到 3 条，分支各不同
  ```
- [ ] **T3 让两个 Codex 实例在各自 worktree 干活**：开两个终端，各自 `cd` 进一个 worktree 再启动 Codex，给互不相干的小任务：
  ```bash
  # 终端 1
  cd ../M05-01-codex-feat && codex      # 任务："在 app.txt 末尾追加一行 feature change"
  # 终端 2
  cd ../M05-01-codex-bug  && codex      # 任务："新建 fix.txt，写一行 bugfix"
  ```
  让它们各自跑完。（app 用户：也可在 thread composer 选 "Worktree" + 起始分支各起一个 thread。）
- [ ] **T4 验证文件隔离（核心）**：回到 bugfix-b 和主仓，确认看不到 feature-a 的改动：
  ```bash
  cd ../M05-01-codex-bug && cat app.txt     # 仍是 v1 —— 看不到 feature-a 的追加 ✅
  cd ../M05-01-codex      && cat app.txt     # 仍是 v1 ✅
  cd ../M05-01-codex-feat && cat app.txt     # 这里才有 feature change ✅
  ```
  把四处输出（含 bugfix-b 里独有的 `fix.txt`）存进 `evidence-isolation.txt`。
- [ ] **T5 撞一次硬约束**：试着在第二个 worktree 也 check out 已被占用的分支，观察报错：
  ```bash
  git worktree add ../M05-01-codex-dup feature-a   # 预期报错：branch 'feature-a' is already checked out
  ```
  把报错存进 `evidence-constraint.txt`，并用一句话写出 Codex 在 app 里用什么绕开它（提示：detached HEAD + Handoff）。
- [ ] **T6 体会"全新 checkout 不带本地东西"**：在主仓建一个被 gitignore 的本地文件，确认它**不在** worktree 里：
  ```bash
  cd ../M05-01-codex && printf "node_modules/\n.env\n" > .gitignore && git add .gitignore && git commit -m "gitignore"
  printf "SECRET=xxx\n" > .env                  # untracked + gitignored
  cd ../M05-01-codex-feat && ls -a | grep -c .env   # 输出 0 —— worktree 里没有 .env ✅
  ```
  记一句话结论到 `evidence-fresh-checkout.txt`：Codex 在哪个 worktree 干活，就得先在那个 worktree 各自 setup（装依赖 / 补 `.env`）。
- [ ] **T7（Codex app 原生 worktree + 取回）**：若有 Codex app——在 thread composer 选 "Worktree" + 起始分支起一个 thread，观察它在 `$CODEX_HOME/worktrees` 的 detached HEAD 状态；干一点活后用 **Handoff** 把它移到 Local，或用 **"Create branch here"** 建分支准备 PR。把观察存 `evidence-codex-app.txt`。（只用 CLI 则写一句话说明 Codex app 这条路径的取回方式。）
- [ ] **T8 清理（按有无改动分流）**：
  ```bash
  cd ../M05-01-codex
  git worktree remove ../M05-01-codex-bug              # 无未提交改动 → 直接成功（若 Codex 建了 fix.txt 未提交则需 --force）
  git worktree remove --force ../M05-01-codex-feat     # 有改动 → 加 --force 才删
  git worktree list                                    # 回到只剩主 checkout
  ```
  把"哪个能直接删、哪个要 `--force`"记进 `evidence-cleanup.txt`。
- [ ] **T9（可选 · CC 跨工具体感）**：在主仓先跑一次 `claude` 接受 trust，再 `claude --worktree demo`，对比"CC 一键建+进 worktree、退出按有无改动自动清"与"Codex 手动 git worktree + 起 codex / app 选 Worktree + Handoff"两种封装的差别。

## 验收 · 出师标准（可自检）
- [ ] `evidence-isolation.txt` 显示：feature-a 改了 `app.txt`、bugfix-b 建了 `fix.txt`，两边**互相看不到**对方的改动（实测隔离成立）。
- [ ] 你撞到了"一个分支只能在一处 checkout"的报错，并能说出 Codex app 用 detached HEAD + Handoff 绕开它（`evidence-constraint.txt`）。
- [ ] 你能说清：Codex 的 worktree 是 **app 功能**（thread composer 选 Worktree），CLI 走底层 git worktree + 起 `codex`；新 worktree 为什么不含 `.env`/依赖；取回用 **Handoff / "Create branch here"**。
- [ ] 你能回答："这个仓我并行开几个 worktree 合适？为什么不是越多越好？"——答案落在**你的 review 带宽**，不是工具上限。
> 全部打勾 = 通过 LAB-M05-01-codex。回 `进度.md` 的「Codex 伴随 lab 进度」标记完成（按 `START-HERE.md` 写回顺序）。

## 踩坑回填（遇到就记：现象 / 原因 / 解决）
-（留空）

## 主动回忆关卡（合上本文件答）
1. worktree 隔离了什么、没隔离什么？（文件 / 协调 / 依赖 / review 各算哪类）
2. Codex 用 worktree 有哪两条路径（app vs CLI）？它们最终都落到什么？CC 的 `--worktree` 在这里对应谁？
3. git 的"一个分支只能在一处 checkout"硬约束，Codex 用什么机制绕开？取回工作用哪两个功能？
4. 如果让这套并行 worktree 无人值守跑整夜，真正限制你"早上能合几个"的是什么？（提示：orchestration tax）

## 延伸阅读（非完成本 lab 所必需）
- SRC-0110 Worktrees（Codex app）https://developers.openai.com/codex/app/worktrees
- SRC-0210 Run parallel sessions with worktrees（CC，对比 `--worktree`）https://code.claude.com/docs/en/worktrees.md
- SRC-0006 The orchestration tax（Addy）https://addyosmani.com/blog/orchestration-tax/
