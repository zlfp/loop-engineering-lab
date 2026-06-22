---
id: M05
title: Worktrees（并行隔离）
type: module
status: doing
updated: 2026-06-16
source_refs: [SRC-0110, SRC-0210, SRC-0006]
---

# M05 · Worktrees（并行隔离）

## 一句话结论

**Worktree 让多个 agent 在同一个仓库里并行而不互相踩文件——但它只解决"机械冲突"，没解决"你只有一双眼睛 review"。** 把一个 repo 物理切成 N 个独立工作目录（各有自己的文件和分支、共享同一份 `.git` 历史），并行的 agent 就不再覆盖彼此的改动。可真正的天花板从来不是"工具能开几个 worktree"，而是**你 review 得过来几个**。（SRC-0210, SRC-0006）

---

## 一、为什么重要：并行的瓶颈不在机器，在你

把活分给 5 个 agent 同时跑，听起来吞吐 ×5。但它们改的是同一个仓库——不隔离就会互相覆盖文件、抢同一个分支、把彼此的半成品搅在一起。**worktree 就是那层机械隔离**：每个 agent 一个独立 checkout，编辑互不可见，直到你主动合并。（SRC-0210）

但隔离机械冲突≠提升真实产出。Addy 把多 agent 管理的隐藏成本叫 **"orchestration tax"（编排税）**：启动 agent 很便宜，**审查和整合它们的产出很贵，而且全压在你身上**。系统的吞吐 = 那个串行步骤（你 review）的吞吐——你才是"一切必经的单线程锁"。（SRC-0006）

> 一句最该记住的话：**"Scale fleet to review rate, not the UI."**（按你的 review 速率定并行数，不是按界面能开几个）。五个 agent 不是"一份活干五遍"，而是**五次冷重载 + 一个一直在后台担心"哪个线程在静默失败"的脑进程**。（SRC-0006）

所以本模块的正确姿势是：**worktree 解决"它们别互相踩"，你解决"我 review 得过来"——两件事都要做对，少一个并行都是假的。**

---

## 二、核心心智模型

### 1）worktree = 一个 repo 切成 N 个独立工作目录，共享一份历史
一个 git worktree 是**独立的工作目录**：有自己的文件、自己当前 check out 的分支，但**共享同一个 `.git` 仓库历史和 remote**。在 worktree A 改文件，worktree B 完全看不到。这就是"同仓并行不打架"的物理基础。（SRC-0210）

```mermaid
flowchart TB
    G["共享的 .git（历史 + remote）"]
    subgraph WA["worktree A（分支 feature-a）"]
        FA["独立文件树<br/>agent-1 在改"]
    end
    subgraph WB["worktree B（分支 bugfix-b）"]
        FB["独立文件树<br/>agent-2 在改"]
    end
    subgraph WC["worktree C（分支 tests-c）"]
        FC["独立文件树<br/>agent-3 在改"]
    end
    G --- WA
    G --- WB
    G --- WC
```

### 2）隔离层 ≠ 协调层：worktree 只管文件，分工要靠 subagent/agent team
worktree 处理的是**文件隔离**；至于"谁干什么、干完怎么汇报"那是 subagent / agent team（M04）的事。两者正交、要搭配：**subagent 负责分工与校验，worktree 负责让它们的并行编辑不冲突。** CC 甚至能让 subagent 直接跑在自己的 worktree 里（`isolation: worktree`）。（SRC-0210）

### 3）worktree 是全新 checkout——你的本地配置和依赖不会自动跟过去
新建的 worktree 是从某个分支拉出的**干净树**，**不含 untracked 文件**（`.env`、`node_modules`、本地 secrets 都不在）。所以"在主目录跑得好好的，进 worktree 就 `npm test` 报错"是常态——你得**在每个 worktree 各自初始化环境**（装依赖、建虚拟环境、补 `.env`）。（SRC-0210）

### 4）真正的约束：你是 AI agent 的 GIL
```mermaid
flowchart LR
    A1["agent-1<br/>(worktree A)"] --> R
    A2["agent-2<br/>(worktree B)"] --> R
    A3["agent-3<br/>(worktree C)"] --> R
    A4["agent-4<br/>(worktree D)"] --> R
    A5["agent-5<br/>(worktree E)"] --> R
    R["🧍 你：唯一的 review/judgment 入口<br/>（串行 · 一切必经）"] --> M["合并进主线"]
```
机械隔离可以无限开，但所有产出都得**穿过你这一个串行的 review 门**。Amdahl 定律在这里就是：并行收益被串行部分（你的判断）卡死。**开多少 worktree，看你 review 带宽，不看工具上限。**（SRC-0006）

---

## 三、Claude Code 怎么做（SRC-0210）

### 起一个 worktree 会话
- **`--worktree <name>`（或 `-w`）**：创建隔离 worktree 并在其中启动 Claude。默认建在仓库根的 **`.claude/worktrees/<name>/`**，并开一个新分支 **`worktree-<name>`**。
  ```bash
  claude --worktree feature-auth      # 一个终端
  claude --worktree bugfix-123        # 另一个终端，互不干扰
  claude --worktree                   # 省略名字，自动生成如 bright-running-fox
  ```
- **会话中临时切**：可以直接对 Claude 说"work in a worktree"，它用 **`EnterWorktree`** 工具现建一个；在 worktree 之间切换也走这个工具，旧 worktree 留在盘上不动。
- **desktop app**：为**每个新会话自动建** worktree，不用手动开。
- **首次 trust**：在某目录第一次用 `--worktree` 前，要先跑一次 `claude` 接受 workspace trust 对话框；非交互 `claude -p --worktree` 跳过该检查。

### 选 base 分支
- 默认从 **`origin/HEAD`** 分叉（干净、对齐 remote）；无 remote 或 fetch 失败则退回本地 `HEAD`。
- 想总是带上你的未推送提交：在 settings 设 **`worktree.baseRef: "head"`**（只接受 `"fresh"` / `"head"`）。
- 直接基于某个 PR 建：**`claude --worktree "#1234"`**（CC 会 fetch `pull/1234/head`，建在 `.claude/worktrees/pr-1234`）。

### 把本地配置带进去：`.worktreeinclude`
worktree 不含 untracked 文件。在项目根放一个 **`.worktreeinclude`**（用 `.gitignore` 语法），CC 建 worktree 时会**自动把匹配且本身被 gitignore 的文件复制进去**（tracked 文件不会重复）：
```text
.env
.env.local
config/secrets.json
```
对 `--worktree`、subagent worktree、desktop 并行会话都生效。

### 让 subagent 在 worktree 里并行
给自定义 subagent 的 frontmatter 加 **`isolation: worktree`**，每个 subagent 拿到一个**临时 worktree**；**无改动结束时自动移除**。（这就是 M04 的 subagent 并行 + 本模块隔离的合体。）

### 清理（按"有没有改动"分流）
- **无改动**（无未提交改动 / 无 untracked / 无新 commit）：退出时**自动移除** worktree 和分支（若会话有命名则改为提示，方便你留着）。
- **有改动**：提示你**保留还是移除**（移除会丢弃未提交改动）。
- **非交互 `-p`**：没有退出提示，**不自动清理**，要手动 `git worktree remove`。
- subagent / background 的 worktree：超过 **`cleanupPeriodDays`** 且无改动时被定期清扫；`--worktree` 手建的**永远不被这个清扫删**。
- agent 运行期间 CC 会 `git worktree lock` 它的 worktree，防止被并发清理误删。

### 手动管理（要精确控制位置/分支时）
```bash
git worktree add ../project-feature-a -b feature-a   # 新分支
git worktree add ../project-bugfix bugfix-123        # 已有分支
git worktree list                                    # 列出
git worktree remove ../project-feature-a             # 用完删（带改动加 --force）
```
> ⚠️ 手建的 worktree 记得**各自初始化开发环境**（装依赖 / 虚拟环境 / setup）。
> Tip：把 `.claude/worktrees/` 加进 `.gitignore`，免得它在主 checkout 里显示为 untracked。

### 非 git VCS
SVN / Perforce / Mercurial 等：配 **`WorktreeCreate` / `WorktreeRemove`** hooks 提供自定义创建/清理逻辑（此时 `.worktreeinclude` 不生效，要在 hook 脚本里自己复制本地配置）。

---

## 四、Codex 怎么做（SRC-0110）

- **是什么**：worktrees 让 Codex 在同一项目里**跑多个独立任务而互不干扰**；**automations**（定时任务）跑在**专用 background worktree** 上，不碰你正在进行的工作。
- **怎么建**：
  - **自动**：automations 用 Codex 托管的 worktree，开在独立 checkout 上。
  - **手动**：在 thread composer 里选 **"Worktree"**，并选一个**起始分支**。
- **存放与状态**：Codex 托管 worktree 建在 **`$CODEX_HOME/worktrees`**，处于 **"detached HEAD"** 状态。系统默认**保留最近 15 个** worktree，超限自动删除（但保留 snapshots）。
- **取回 / 合并（Handoff）**：**Handoff** 让你在环境间移动一个 thread——
  - 用 **"Create branch here"** 建一个永久分支，用来开 PR；
  - 或用 Handoff 把工作**移到 Local**，在你常用的 IDE 里检查、测试。
- **硬约束**：Git 只允许**一个分支同时在一处 check out**。所以要么 commit 改动再切分支，要么用 Handoff 安全地把工作挪走——Codex 用 detached HEAD 正是为绕开这个约束。

---

## 五、双工具对照表

| 维度 | Claude Code | Codex |
|---|---|---|
| 创建入口 | `--worktree`/`-w`、会话中 `EnterWorktree`、desktop 每会话自动 | thread composer 选 "Worktree"、automations 自动 |
| 存放位置 | `.claude/worktrees/<name>/` | `$CODEX_HOME/worktrees` |
| 分支策略 | 新分支 `worktree-<name>`，默认从 `origin/HEAD` | detached HEAD，自选起始分支 |
| 基于 PR 建 | `--worktree "#1234"` | （commit 后 Handoff / Create branch） |
| 本地配置带入 | `.worktreeinclude`（复制 gitignored 文件） | 手动 setup |
| subagent 隔离 | frontmatter `isolation: worktree`（无改动自动清） | automations 用 background worktree |
| 取回 / 合并 | commit + 手动 merge / PR | **Handoff**（移到 Local）/ "Create branch here" 建 PR 分支 |
| 清理 | 无改动自动；有改动提示；`cleanupPeriodDays` 扫；运行时 `git worktree lock` | 默认留最近 15 个，超限自动删（留 snapshot） |
| 数量上限 | 无硬上限（受**你的 review 带宽**约束） | 默认 15 个最近 |

> 共同形状：**把一个 repo 物理切成 N 个独立 checkout（共享 `.git`），每个 agent 一个，文件互不干扰；用完按"有无改动"决定清理。** 差别只在存放位置、分支策略（CC 新分支 vs Codex detached HEAD）、和取回方式（CC 手动 merge/PR vs Codex Handoff）。

---

## 六、实操建议

1. **按 review 速率定并行数，别按 UI**：worktree 能开 N 个不代表你该开 N 个。多数人实际并行数是 **low single digit**（个位数低段）。"Scale fleet to review rate, not the UI."（SRC-0006）
2. **每个 worktree 各自初始化环境**：它是干净 checkout，`.env`/`node_modules`/虚拟环境都不在。CC 用 `.worktreeinclude` 自动带 gitignored 配置；手建的要自己 `npm install` / 建 venv。（SRC-0210）
3. **subagent 并行编辑同仓时开 `isolation: worktree`**：避免它们互相踩，且无改动会自动清。（SRC-0210）
4. **把 `.claude/worktrees/` 加进 `.gitignore`**：否则它在主 checkout 里显示为一堆 untracked。（SRC-0210）
5. **一个分支只能在一处 checkout**：撞上"branch already checked out"时，要么 commit 切分支，要么（Codex）用 Handoff/detached HEAD 绕开。（SRC-0110）
6. **worktree 是隔离层，不是协调层**：要完成"分工 + 隔离"，得叠加 M04 的 subagent / agent team。（SRC-0210）
7. **警惕编排税的隐性成本**：context 切换、"哪个线程在悄悄挂"的焦虑、疲劳下的认知投降、代码库心智模型衰退——这些都不在你开 worktree 时显示出来，但都在偷你的产出。（SRC-0006）

---

## 七、常见误解

- **误解："worktree 能让我无限并行。"** 错。机械隔离无上限 ≠ 你 review 得过来；瓶颈是你这只串行的 GIL，并行收益被你的判断带宽卡死。（SRC-0006）
- **误解："worktree 复制了我的整个环境。"** 错。它是全新 checkout，untracked 的 `.env`/`node_modules` 不在；要 `.worktreeinclude` 或手动 setup，否则一进去就跑不起来。（SRC-0210）
- **误解："同一个分支能在两个 worktree 同时改。"** 错。git 只允许一个分支在一处 checkout。（SRC-0110）
- **误解："并行五个 agent = 五倍产出。"** 错。是 5 次冷重载 + 持续的担心税；"feeling busy ≠ being productive"。（SRC-0006）
- **误解："worktree 自己会善后。"** 半对。无改动的会自动清，有改动的会提示/留着；但 `-p` 非交互完全不清，得手动 `git worktree remove`。（SRC-0210）

---

## 八、主动回忆关卡（合上文档，用自己的话答）

1. worktree 到底隔离了什么、**没**隔离什么？（提示：文件 vs 协调 / 依赖 / 你的 review）
2. 为什么刚建好的 worktree 里 `npm test` 可能直接报错？CC 和 Codex 各自怎么把本地配置/依赖带进去？
3. "orchestration tax（编排税）"是什么？为什么并行 agent 数不该照"UI 能开几个"来定，而要照什么定？
4. git 的"一个分支只能在一处 checkout"这条硬约束，Codex 用什么机制绕开？
5. 场景应用：你要在一个仓库里**同时**让 3 个 agent 分别做"加功能 / 修 bug / 写测试"，要它们互不踩文件、你早上能逐个 review。说清你会怎么用 worktree（CC 或 Codex 均可）安排：隔离、环境初始化、并行数、取回合并；并解释**为什么你不开 8 个**。（答到 2 分以上算过理解关）

> 评分：0=答不出 / 1=要翻原文 / 2=能独立解释 / 3=能独立应用并讲失败模式。

## 九、出师标准（能力，不是"读完了"）
- [ ] 能讲清 worktree **隔离什么（文件）、不隔离什么（依赖 / 环境 / 你的 review 带宽）**，以及"机械冲突 vs review 瓶颈"的区别。
- [ ] 能用 CC（`--worktree` 或手动 `git worktree add`）或 Codex（thread composer 选 Worktree）起一个隔离会话，并知道怎么把 `.env`/依赖带进去、用完怎么按"有无改动"清理。
- [ ] 完成 `LAB-M05-01`：在一个真实仓库里开 ≥2 个并行 worktree 各跑一个 agent，**实测**它们互不踩文件，并正确清理。

## 十、关联 lab
- `LAB-M05-01`（见 `模块/050-worktrees-lab.md`）

---

## 本模块依据来源
- SRC-0210 — Run parallel sessions with worktrees（CC）https://code.claude.com/docs/en/worktrees.md
- SRC-0110 — Worktrees（Codex app）https://developers.openai.com/codex/app/worktrees
- SRC-0006 — The orchestration tax（Addy）https://addyosmani.com/blog/orchestration-tax/
