---
id: LAB-M04-01-codex
module: M04
tool: codex
type: lab
status: todo
updated: 2026-06-16
source_refs: [SRC-0125, SRC-0127, SRC-0001]
required_env: [已安装并登录的 Codex]
---

# LAB-M04-01-codex · 用 Codex 搭一条 maker→checker 链，让 checker 挡下 maker 会放过的问题

> 本 lab 自包含：只读本文件即可完成，**无需回翻任何学习 md**。这是 `LAB-M04-01`（CC 版）的 **Codex 版**。
> 🔒 红线：agent 定义文件里**绝不**写 API key / token / 密码。

## 目标（Why）
做完你能：(1) 在 Codex 里定义一个**独立 checker subagent**（不同指令、可不同模型/effort）；(2) **亲手验证** checker 能挡下一个 maker 自评会放过的问题；(3) 体会"独立 verifier 才是你敢走开的前提"；(4) 会用 Codex 的内置 agent 与自定义 TOML agent。

## 真实场景
maker 改完代码、自评"done"，但有个它没写测试的**边界 case**悄悄挂了。无人值守 loop 里这种"自我盖章"就是事故来源。用独立 checker 把它逼出来。

## 内联上下文（做本练习需要知道的最小知识）
- **maker/checker**：写的人和查的人分开。同一模型用同样指令查自己≈没查；checker 要**不同指令、有时不同/更强模型**，对照规格和边界 case 找漏，且**要求证据**（"看起来对"不算）。
- **subagent = 独立 context**：脏活在它自己窗口干，结果汇总回主线。
- **Codex 自定义 subagent**：TOML 文件，`.codex/agents/<name>.toml`（项目）或 `~/.codex/agents/<name>.toml`（用户）。字段：必需 `name` / `description` / `developer_instructions`（定义行为的核心指令）；可选 `model` / `model_reasoning_effort` / `sandbox_mode` / `mcp_servers`。所以你的 checker 可以是"强模型 + 高 reasoning effort"。**注意别和 skill 路径混**：Codex 的 **subagent 在 `.codex/agents/`**，而 **skill 在 `.agents/skills/`**（根目录不同，M03 用过）。
- **触发与编排**：Codex 只在你**显式要求**时 spawn，可**并行**多个；它负责 spawn/路由/等待/收尾，等所有结果齐了**汇总成一条回复**。
- **内置三个 agent**：`default`（通用）、`worker`（执行）、`explorer`（只读探索）——可直接用，或自定义。
- **`auto-review`**（SRC-0127）：Codex 把 maker/checker 产品化的自动审查机制，可了解。

## 前置与检查命令
```bash
codex --version
git --version
mkdir -p ~/loop-lab/M04-01-codex && cd ~/loop-lab/M04-01-codex && git init   # 或用真实 repo
```

## 工作目录
你的真实 repo，或 `~/loop-lab/M04-01-codex/`。evidence 放工作目录。

## 任务清单（勾选即断点）
- [ ] **T1 造一个"会被放过"的缺陷**：写一个小函数（如 `divide(a,b)` / `parseRange("3-7")`），故意留一个边界 bug（除零 / 空输入 / 越界），再写一个**不覆盖该边界**的测试，让它"测试通过、其实有 bug"。
- [ ] **T2 定义 checker subagent（TOML）**：建 `.codex/agents/checker.toml`：`name = "checker"`、`description = "对照规格审查代码，专找边界/错误处理/未测路径，要求证据"`、`developer_instructions = """你是独立审查者。不要相信'看起来对'。逐条对照规格和边界 case，列出 maker 漏掉的，并给出能复现的证据。"""`，可加 `model` / `model_reasoning_effort`（调高）。
- [ ] **T3 maker 干活**：让 Codex（或内置 `worker`）实现/改这个函数，并让它**自评是否 done**。记结论到 `evidence-maker.txt`。
- [ ] **T4 checker 审查**：显式请求 Codex spawn 你的 `checker` 审同一产出。看它**是否指出 T1 那个边界缺陷**。存 `evidence-checker.txt`。
- [ ] **T5 对比实验**：让 maker **自己**再审一遍，对比 checker 结果，体会"自评太松"。存 `evidence-compare.txt`。
- [ ] **T6（可选）调强 checker**：把 `model_reasoning_effort` 调高或换更强 `model`，看挑出的问题是否更多。
- [ ] **T7（可选·跨工具体感）**：在 CC 的 `.claude/agents/checker.md`（frontmatter `name`/`description`/`tools`/`model` + 正文 system prompt）定义同一个 checker，体会"同一形状、两种文件格式（Codex TOML vs CC markdown frontmatter）"。

## 验收 · 出师标准（可自检）
- [ ] checker **挡下了至少一个 maker（自评）会放过的问题**（对比 evidence-maker vs evidence-checker）。
- [ ] 你的 checker 定义里，它与 maker 有**明确不同的指令**（和/或不同模型/effort）。
- [ ] 你能口头说清：为什么自评不够、Codex subagent 怎么 spawn+汇总、内置 `default`/`worker`/`explorer` 各干嘛。
> 全部打勾 = 通过。回 `进度.md` 的「Codex 伴随 lab 进度」标记完成。

## 踩坑回填（遇到就记：现象 / 原因 / 解决）
-（留空）

## 主动回忆关卡（合上本文件答）
1. 你的 checker 和 maker 差在哪（指令/模型/effort）？哪点最关键？
2. Codex 自定义 subagent 用什么文件格式、必需哪三个字段？和 CC 的定义方式差在哪？
3. 如果让这条链无人值守跑整夜，你还要加什么才敢早上直接 merge？

## 延伸阅读（非完成本 lab 所必需）
- SRC-0125 Subagents（Codex）https://developers.openai.com/codex/subagents
- SRC-0127 Auto-review（Codex）https://developers.openai.com/codex/concepts/sandboxing/auto-review
- SRC-0001 Loop Engineering（maker/checker 一节）https://addyosmani.com/blog/loop-engineering/
