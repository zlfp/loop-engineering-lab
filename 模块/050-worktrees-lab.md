---
id: LAB-M05-01
module: M05
tool: claude-code
type: lab
status: todo
updated: 2026-06-16
source_refs: [SRC-0210, SRC-0110, SRC-0006]
required_env: [已安装并登录的 Claude Code]
---

# LAB-M05-01 · 开两个并行 worktree，亲手验证"互不踩文件"与"按改动清理"

> 本 lab 自包含：只读本文件即可完成，**无需回翻任何学习 md**。
> 🔒 红线：任何文件里**绝不**写 API key / token / 密码。

## 目标（Why）
做完你能：(1) 用 `git worktree` 把一个仓库切成**多个独立工作目录**，让并行 agent 互不踩文件；(2) **亲手验证**隔离边界——在 worktree A 改文件，worktree B 看不到；(3) 撞一次"一个分支只能在一处 checkout"的硬约束并理解它；(4) 体会"全新 checkout 不带本地配置/依赖"以及清理如何**按有无改动分流**；(5) 想清楚"我该开几个并行"——答案是按 review 带宽，不是按工具上限。

## 真实场景
你想**同时**让一个 agent 加功能、另一个修 bug。它们改的是同一个仓库——不隔离就会互相覆盖文件、抢同一个分支。你要用 worktree 给每个 agent 一块独立地盘，跑完再逐个 review 合并。

## 内联上下文（做本练习需要知道的最小知识）
- **git worktree = 一个仓库切出的独立工作目录**：有自己的文件、自己 check out 的分支，但**共享同一份 `.git` 历史和 remote**。在一个 worktree 改文件，另一个完全看不到。这就是"同仓并行不打架"的物理基础。
- **手动建/管理**：
  - `git worktree add <路径> -b <新分支>` —— 在新分支上建一个 worktree
  - `git worktree add <路径> <已有分支>` —— 基于已有分支建
  - `git worktree list` —— 列出所有 worktree 及各自分支
  - `git worktree remove <路径>` —— 删除（带未提交改动时加 `--force`）
- **硬约束**：git **只允许一个分支同时在一处 check out**。在两个 worktree 都想 check out 同一个分支会报 "branch ... is already checked out"。
- **全新 checkout 不含 untracked 文件**：新 worktree 里没有 `.env`、`node_modules` 等被 gitignore 的东西，所以"主目录能跑、worktree 里跑不起来"很正常——要在每个 worktree **各自初始化环境**。
- **Claude Code 的封装（可选用）**：
  - `claude --worktree <name>` —— 建一个隔离 worktree 并在其中启动 Claude，默认在 `.claude/worktrees/<name>/`、新分支 `worktree-<name>`。首次在某目录用 `--worktree` 前，先跑一次 `claude` 接受 trust 对话框。
  - 项目根放 `.worktreeinclude`（`.gitignore` 语法）可让 CC 建 worktree 时**自动复制**匹配且被 gitignore 的本地配置（如 `.env`）。
  - 清理分流：**无改动**退出时自动移除 worktree+分支；**有改动**会提示保留/移除；`-p` 非交互**不自动清**，要手动 `git worktree remove`。
  - 建议把 `.claude/worktrees/` 加进 `.gitignore`。
- **Codex 的封装（可选了解）**：thread composer 选 "Worktree" + 起始分支；托管 worktree 在 `$CODEX_HOME/worktrees`，detached HEAD；用 **Handoff** 把工作移到 Local，或 "Create branch here" 建 PR 分支。
- **为什么不无脑多开**：worktree 隔离的是**机械冲突**；所有产出最终都得穿过**你这一个串行的 review 门**。并行数应按你的 review 速率定，不是按 UI 能开几个——"Scale fleet to review rate, not the UI."

## 前置与检查命令
```bash
git --version
# 可选（要做 CC 部分时）：
# claude --version
```
- `required_env`：无（本 lab 核心是纯 git 操作，不需要任何密钥）。

## 工作目录
一个**临时测试仓**（推荐，零风险）：`~/loop-lab/M05-01/`。evidence 放该工作目录。
```bash
mkdir -p ~/loop-lab/M05-01 && cd ~/loop-lab/M05-01
git init && git commit --allow-empty -m "init"
printf "v1\n" > app.txt && git add app.txt && git commit -m "add app.txt"
```

## 任务清单（勾选即断点）
- [ ] **T1 准备主仓**：在 `~/loop-lab/M05-01/` 建好仓库与一个文件 `app.txt`（见上"工作目录"）。`git worktree list` 此时应只有一条（主 checkout）。
- [ ] **T2 开两个并行 worktree**：
  ```bash
  git worktree add ../M05-01-feat -b feature-a    # agent-1 的地盘
  git worktree add ../M05-01-bug  -b bugfix-b     # agent-2 的地盘
  git worktree list                               # 应看到 3 条，分支各不同
  ```
- [ ] **T3 验证文件隔离（核心）**：在 feature-a 改 `app.txt`，回主仓和 bugfix-b 看它**没变**。
  ```bash
  cd ../M05-01-feat && printf "feature change\n" >> app.txt
  cd ../M05-01-bug  && cat app.txt     # 仍是 v1 —— 看不到 feature-a 的改动 ✅
  cd ../M05-01      && cat app.txt     # 仍是 v1 ✅
  ```
  把三处 `cat app.txt` 的输出存进 `evidence-isolation.txt`。
- [ ] **T4 撞一次硬约束**：试着在第二个 worktree 也 check out 已被占用的分支，观察报错：
  ```bash
  git worktree add ../M05-01-dup feature-a    # 预期报错：branch 'feature-a' is already checked out
  ```
  把报错存进 `evidence-constraint.txt`，并用一句话解释为什么 git 这么设计。
- [ ] **T5 体会"全新 checkout 不带本地东西"**：在主仓建一个被 gitignore 的本地文件，确认它**不在** worktree 里：
  ```bash
  cd ../M05-01 && printf "node_modules/\n.env\n" > .gitignore && git add .gitignore && git commit -m "gitignore"
  printf "SECRET=xxx\n" > .env          # untracked + gitignored
  cd ../M05-01-feat && ls -a | grep -c .env   # 输出 0 —— worktree 里没有 .env ✅
  ```
  记一句话结论到 `evidence-fresh-checkout.txt`：要让 worktree 拿到 `.env`/依赖，得手动 setup（或 CC 的 `.worktreeinclude`）。
- [ ] **T6 清理（按有无改动分流）**：
  ```bash
  cd ../M05-01
  git worktree remove ../M05-01-bug              # 无改动 → 直接成功
  git worktree remove ../M05-01-feat             # 有未提交改动 → 预期报错
  git worktree remove --force ../M05-01-feat     # 加 --force 才删
  git worktree list                              # 回到只剩主 checkout
  ```
  把"哪个能直接删、哪个要 `--force`"记进 `evidence-cleanup.txt`。
- [ ] **T7（可选 · CC 并重）**：在主仓先跑一次 `claude` 接受 trust，再 `claude --worktree demo`，确认它建在 `.claude/worktrees/demo/`、分支 `worktree-demo`；退出时观察"无改动自动清"。把观察记进 `evidence-cc.txt`。
- [ ] **T8（可选 · Codex 并重）**：若有 Codex app，在 thread composer 选 "Worktree" + 一个起始分支起一个 thread，体会它在 `$CODEX_HOME/worktrees` 的 detached HEAD 状态，以及 Handoff / "Create branch here" 的取回方式。

## 验收 · 出师标准（可自检）
- [ ] `evidence-isolation.txt` 显示：feature-a 改了 `app.txt`，bugfix-b 和主仓**都没变**（实测隔离成立）。
- [ ] 你撞到了"一个分支只能在一处 checkout"的报错，并能解释它（`evidence-constraint.txt`）。
- [ ] 你能说清：新 worktree 为什么不含 `.env`/依赖、两种工具各自怎么把本地配置带进去；清理为什么"无改动自动、有改动要 `--force`/提示"。
- [ ] 你能回答："这个仓我并行开几个 worktree 合适？为什么不是越多越好？"——答案落在**你的 review 带宽**，不是工具上限。
> 全部打勾 = 通过 LAB-M05-01。回 `进度.md` 把 M05 的 `踩坑回填/出师通过` 更新（按 `START-HERE.md` 写回顺序）。

## 踩坑回填（遇到就记：现象 / 原因 / 解决）
-（留空）

## 主动回忆关卡（合上本文件答）
1. worktree 隔离了什么、没隔离什么？（文件 / 协调 / 依赖 / review 各算哪类）
2. 你在 T4 撞到的约束是什么？Codex 用什么机制绕开它？
3. 如果让这套并行 worktree 无人值守跑整夜，真正限制你"早上能合几个"的是什么？（提示：orchestration tax）

## 延伸阅读（非完成本 lab 所必需）
- SRC-0210 Run parallel sessions with worktrees（CC）https://code.claude.com/docs/en/worktrees.md
- SRC-0110 Worktrees（Codex app）https://developers.openai.com/codex/app/worktrees
- SRC-0006 The orchestration tax（Addy）https://addyosmani.com/blog/orchestration-tax/
