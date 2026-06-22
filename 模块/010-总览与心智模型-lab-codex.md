---
id: LAB-M01-01-codex
module: M01
tool: codex
type: lab
status: done
updated: 2026-06-20
source_refs: [SRC-0001, SRC-0107, SRC-0101, SRC-0004]
required_env: [已安装并登录的 Codex（CLI 或 app）]
---

# LAB-M01-01-codex · 用 Codex 跑通你的第一个最小 loop，并建立 loop 体感

> 本 lab 自包含：只读本文件即可完成，**无需回翻任何学习 md**。这是 `LAB-M01-01`（Claude Code 版）的 **Codex 版**，独立可做。
> 🔒 红线：本文件及产物里**不要**写入任何 API key / token / 密码，只记环境变量名。

## 目标（Why）
做完你能：(1) 亲手区分"内层 agentic loop（工具自带）"和"外层 loop engineering（你设计）"的体感；(2) 用磁盘状态文件让任务可断点续传；(3) 在 **Codex** 里跑通"按条件停"（`/goal`），并搞清 Codex **没有**会话内"按节拍重跑"、它的对应物是 **Automations**；(4) 把一个真实重复任务映射到 5+1 框架。

## 真实场景
你有一个每周手动做的小任务（跑测试修挂掉的 / 汇总 CI 失败 / 升级依赖）。本 lab 用一个**玩具 repo** 在 Codex 里把"loop 的形状"跑通。

## 内联上下文（做本练习需要知道的最小知识）
- **两个 loop**：内层 = agent 自动做的「收集上下文 → 行动 → 验证 → 重复」，工具自带；外层 = 你设计的系统，它发现工作、分派、检查、记录、决定下一步。本 lab 练**外层**最小雏形。
- **记忆在磁盘**：模型每个新会话从空白 context 开始、会忘掉上一个会话；"做到哪/下一步"必须写在磁盘文件，别指望它记得。口诀：**agent 会忘，repo 不会**（SRC-0004）。
- **Codex 的两个相关原语**（M07 精讲，这里只用最简形式）：
  - **`/goal`**（Codex 也有）：让 agent 一直干到**一个可验证的停止条件成立**为止，跨轮持续，支持 pause / resume / clear（SRC-0001）。确切语法查 Codex 内 `/help` 或来源 SRC-0107。
  - **⚠️ Codex 没有会话内 `/loop`**：CC 的 `/loop` 是"会话内按节拍重跑"；Codex 对应的是 **Automations tab（app）**——选 project + prompt + 节奏(cadence) + 运行环境，结果落到 **Triage inbox**（SRC-0101）。这是 **app 级定时**，不是会话内命令。两者都属"自动化心跳"，模态不同。

## 前置与检查命令
```bash
# 1) 确认 Codex 可用（CLI 或 app 任一）
codex --version    # 若用 CLI
# 2) 确认 git 可用
git --version
# 3)（如用 API key）只检查是否已设置，不要打印值：
echo "${OPENAI_API_KEY:+OPENAI_API_KEY is set}"
```

## 工作目录
建议：`~/loop-lab/M01-01-codex/`（玩具 repo）。产物（状态文件、映射表、终端输出拷贝）都放这里。

## 任务清单（勾选即断点；中断后从第一个未勾项继续）
- [x] **T1 建玩具 repo**：`mkdir -p ~/loop-lab/M01-01-codex && cd ~/loop-lab/M01-01-codex && git init`，放一两个文件（如一个会失败的小测试 `test.sh`，初始 exit 1）。
- [x] **T2 建磁盘记忆**：在该目录建 `状态.md`，写三段 `## 目标` / `## 已完成` / `## 下一步`，先手写两行。
- [x] **T3 跑一次 Codex `/goal`（按条件停）**：在该目录启动 Codex，给一个**可验证**目标（例："让 `test.sh` 退出码为 0"，或"创建 `done.txt` 且内容含 OK"）。观察它**自己跑到条件成立才停**，不是你手动停。把结果存 `evidence-goal.txt`。
- [x] **T4 体会"按节拍" = Codex Automations（而非 /loop）**：
  - 若有 Codex app：在 **Automations tab** 建一个最简自动化（选这个 project + 一句 prompt + 一个 cadence），跑一次，看结果进 **Triage inbox**。把观察存 `evidence-automation.txt`。
  - 若只用 CLI / 暂不建：用一句话写下结论——**CC 的 `/loop`=会话内按节拍；Codex 的对应物=app 级 Automation**；它们模态不同但都是 loop 的"心跳"。（完整玩法 M07 讲。）
- [x] **T5 失忆实验**：完全新开一个 **Codex 会话**（不复述任何上下文），只让它读 `状态.md`，要求它说出"现在做到哪、下一步是什么"。能正确复述 → 磁盘记忆成立。存 `evidence-amnesia.txt`。
- [x] **T6 5+1 映射表**：在 `映射表.md` 里，把你**一个真实每周重复任务**按六行各填一句：
  - automation（什么触发、多久一次 —— 想想 Codex 是用 Automations tab）
  - worktree（要不要并行隔离、为什么）
  - skill（要把什么项目知识写下来）
  - sub-agent（谁写、谁查）
  - connector（要接哪个真实工具：issue/CI/Slack…）
  - 记忆（状态记在哪个文件/看板）

## 验收 · 出师标准（可自检）
- [ ] T3：Codex `/goal` 那次是**条件成立才停**的（你没手动喊停），`evidence-goal.txt` 能看出停止点对应条件。
- [ ] T4：你能说清 **Codex 没有会话内 `/loop`、它的"按节拍"是 Automations(app)**，并指出和 CC `/loop` 的区别。
- [ ] T5：全新 Codex 会话**仅凭 `状态.md`** 就能正确说出进度与下一步。
- [ ] T6：六项全部填写，且 automation 行（落到 Codex Automations）和 记忆 行具体可执行。
> 全部打勾 = 通过 LAB-M01-01-codex。回 `进度.md` 的「Codex 伴随 lab」区把它标完成。

## 踩坑回填（遇到就记：现象 / 原因 / 解决）
-（留空）

## 主动回忆关卡（合上本文件答）
1. 为什么"状态必须写磁盘"？从"新会话"和"context 压缩"两个层面各说一句。
2. Codex 里"按条件停"和"按节拍重跑"分别用什么？后者为什么不是一个会话内命令？
3. 同一个 loop 心跳，CC 和 Codex 的实现差在哪？这对你"设计工具无关的 loop"有什么启发？

## 延伸阅读（想深入再读，非完成本 lab 所必需）
- SRC-0001 Loop Engineering https://addyosmani.com/blog/loop-engineering/
- SRC-0107 Codex CLI slash commands（含 /goal）https://developers.openai.com/codex/cli/slash-commands
- SRC-0101 Codex Automations https://developers.openai.com/codex/app/automations
- SRC-0004 Long-running agents https://addyosmani.com/blog/long-running-agents/
