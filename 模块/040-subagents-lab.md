---
id: LAB-M04-01
module: M04
tool: claude-code
type: lab
status: todo
updated: 2026-06-15
source_refs: [SRC-0225, SRC-0125, SRC-0001]
required_env: [已安装并登录的 Claude Code]
---

# LAB-M04-01 · 搭一条 maker→checker 链，让 checker 挡下 maker 会放过的问题

> 本 lab 自包含：只读本文件即可完成，**无需回翻任何学习 md**。
> 🔒 红线：agent 定义文件里**绝不**写 API key / token / 密码。

## 目标（Why）
做完你能：(1) 定义一个**独立的 checker subagent**（不同指令、可不同模型）；(2) **亲手验证** checker 能挡下一个 maker 自评会放过的问题；(3) 体会"独立 verifier 才是你敢走开的前提"；(4) 知道何时用 subagent、何时用 agent team。

## 真实场景
maker 改完代码、自评"done"，但有个它没写测试的**边界 case**悄悄挂了。无人值守 loop 里，这种"自我盖章"就是事故来源。你要用一个独立 checker 把它逼出来。

## 内联上下文（做本练习需要知道的最小知识）
- **maker/checker**：写的人和查的人分开。同一个模型用同样指令查自己≈没查；checker 要**不同指令、有时不同/更强模型**，对照规格和边界 case 找漏，且**要求证据**（"看起来对"不算）。
- **subagent = 独立 context、只回摘要**：脏活在它自己窗口干，主线 context 不被淹。
- **Claude Code 定义 subagent**：`.claude/agents/<name>.md`（项目）或 `~/.claude/agents/<name>.md`（用户）。frontmatter：`name` / `description`（决定何时被委派）/ `tools`（限定可用工具）/ `model`（可指定）。正文是该 agent 的 system prompt。`/agents` 命令可辅助创建。
- **Codex 定义 subagent**：`.codex/agents/<name>.toml`，字段 `name` / `description` / `developer_instructions`（+ 可选 `model` / `model_reasoning_effort`）。
- **subagent vs agent team**：只要结果回来 → subagent；worker 之间要互相讨论/挑战 → agent team。

## 前置与检查命令
```bash
claude --version
git --version
mkdir -p ~/loop-lab/M04-01 && cd ~/loop-lab/M04-01 && git init   # 或用你的真实 repo
```

## 工作目录
你的真实 repo，或 `~/loop-lab/M04-01/`。evidence 放工作目录。

## 任务清单（勾选即断点）
- [ ] **T1 造一个"会被放过"的缺陷**：写一个小函数（例：`divide(a,b)` 或 `parseRange("3-7")`），故意留一个边界 bug（除零 / 空输入 / 越界），再写一个**不覆盖该边界**的测试，让它"测试通过、其实有 bug"。
- [ ] **T2 定义 checker subagent**：建 `.claude/agents/checker.md`。frontmatter：`name: checker`、`description:`（"对照规格审查代码，专找边界/错误处理/未测路径，要求证据"）、`tools:` 只给只读+跑测试、`model:`（可选更强）。正文 system prompt：**"你是独立审查者。不要相信'看起来对'。逐条对照规格和边界 case，列出 maker 漏掉的，并给出能复现的证据。"**
- [ ] **T3 maker 干活**：让主 agent（或一个 maker 角色）实现/改这个函数，并让它**自评是否 done**。记下它的结论到 `evidence-maker.txt`。
- [ ] **T4 checker 审查**：调用 checker subagent 审同一产出（CC：让 Claude 委派给 `checker`，或 `/agents` 里调用）。看它**是否指出 T1 那个边界缺陷**。存 `evidence-checker.txt`。
- [ ] **T5 对比实验**：让 maker **自己**再审一遍，对比 checker 的结果。体会"自评太松"。把对比写进 `evidence-compare.txt`。
- [ ] **T6（可选）调强 checker**：给 checker 换更强模型或更严指令，看挑出的问题是否更多。
- [ ] **T7（可选·Codex 并重）**：在 `.codex/agents/checker.toml` 用 `name`/`description`/`developer_instructions` 定义同一个 checker，体会跨工具同一形状。

## 验收 · 出师标准（可自检）
- [ ] checker **挡下了至少一个 maker（自评）会放过的问题**（对比 evidence-maker vs evidence-checker 能看出）。
- [ ] 你的 checker 定义里，它与 maker 有**明确不同的指令**（和/或不同模型）。
- [ ] 你能口头说清：为什么自评不够、subagent 为什么省 context、何时该升级到 agent team。
> 全部打勾 = 通过 LAB-M04-01。回 `进度.md` 把 M04 的 `踩坑回填/出师通过` 更新（按 `START-HERE.md` 写回顺序）。

## 踩坑回填（遇到就记：现象 / 原因 / 解决）
-（留空）

## 主动回忆关卡（合上本文件答）
1. 你的 checker 和 maker 具体差在哪（指令/模型/工具）？哪一点最关键？
2. 这次 checker 抓到的缺陷，maker 自评为什么会放过？
3. 如果让这条链无人值守跑整夜，你还需要加什么才敢早上直接 merge？

## 延伸阅读（非完成本 lab 所必需）
- SRC-0225 Create custom subagents（CC）https://code.claude.com/docs/en/sub-agents.md
- SRC-0125 Subagents（Codex）https://developers.openai.com/codex/subagents
- SRC-0001 Loop Engineering（maker/checker 一节）https://addyosmani.com/blog/loop-engineering/
