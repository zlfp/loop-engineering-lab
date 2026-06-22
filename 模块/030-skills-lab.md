---
id: LAB-M03-01
module: M03
tool: claude-code
type: lab
status: todo
updated: 2026-06-15
source_refs: [SRC-0215, SRC-0115, SRC-0005]
required_env: [已安装并登录的 Claude Code]
---

# LAB-M03-01 · 写一个能被触发的"工作流型"skill

> 本 lab 自包含：只读本文件即可完成，**无需回翻任何学习 md**。
> 🔒 红线：`SKILL.md` 里**绝不**写 API key / token / 密码；要用密钥只写环境变量名。

## 目标（Why）
做完你能：(1) 写出一个**工作流型**（而非说教型）的 `SKILL.md`；(2) **亲手验证**它能被「显式 `/name`」和「隐式（匹配描述）」两种方式触发；(3) 体会"流程 > 说教"、以及"description 是触发器"；(4) 把 CLAUDE.md 里一段已长成流程的内容搬进 skill，给 CLAUDE.md 瘦身。

## 真实场景
你有个**多步重复任务**（发布前检查清单、"先写失败测试再实现"、PR 自查），agent 经常漏步或跳步。skill 就是用来把这种流程"焊死"成 agent 跳不过去的步骤。

## 内联上下文（做本练习需要知道的最小知识）
- **skill = 一个 `SKILL.md`**：顶部 YAML frontmatter（必需 `name`、`description`）+ 正文（给 agent 的指令）。可带 `scripts/`、`references/`、`assets/` 支撑文件。
- **放哪**：Claude Code → 项目 `.claude/skills/<name>/SKILL.md` 或个人 `~/.claude/skills/<name>/SKILL.md`；Codex → `.agents/skills/<name>/SKILL.md`。
- **两种触发**：① 显式：Claude Code 用 `/<name>`，Codex 用 `$<name>`；② 隐式：任务匹配 description 时模型自动选。
- **渐进披露**：只有 description 常驻 context，正文只在被用到时才加载——所以 skill 可以写得长、不费日常 context。
- **写法铁律**：写**工作流**（步骤 + 检查点 + 退出标准），不要写说教长文。description 要**前置触发词**、写清"该/不该触发"。
- **退出标准（verification as hard exit）**：流程里要有一条"必须拿出具体证据才算完成"，"看起来对"不算完。

## 前置与检查命令
```bash
claude --version
git --version
mkdir -p ~/loop-lab/M03-01 && cd ~/loop-lab/M03-01 && git init   # 或用你的真实 repo
```

## 工作目录
你的真实 repo，或 `~/loop-lab/M03-01/`。evidence 放工作目录。

## 任务清单（勾选即断点）
- [ ] **T1 选任务**：挑一个你真重复的**多步**任务（如"发布前检查"、"加测试再实现"）。一句话写下它的"完成标准"。
- [ ] **T2 建 skill 骨架**：`mkdir -p .claude/skills/<name>` 并建 `.claude/skills/<name>/SKILL.md`。
- [ ] **T3 写 frontmatter**：`name` + `description`。description **前置触发词**、明确"该触发/不该触发"。先写一版**具体无聊**的。
- [ ] **T4 写工作流正文**：分步骤（`1. … 2. …`）、每步可检查、**结尾一条"验证即硬退出"**（要具体证据）。**不要**写成一篇道理。
- [ ] **T5 显式触发**：在该目录启动 Claude Code，输入 `/<name>`，看它是否按你的步骤跑。把过程存 `evidence-explicit.txt`。
- [ ] **T6 隐式触发**：新发一句**匹配 description** 的自然语言任务（别提 skill 名），看模型是否自动选中它。存 `evidence-implicit.txt`。
- [ ] **T7 描述对比**：把 description 改成一版"聪明但模糊"的，重试 T6，对比是否还会被自动触发。记下结论（体会"无聊具体 > 聪明模糊"）。
- [ ] **T8 给 CLAUDE.md 瘦身**：从 `CLAUDE.md` 里挑一段"已经长成多步流程"的内容，搬进一个 skill，确认 CLAUDE.md 变短、能力没丢。
- [ ] **T9（可选·Codex 并重）**：把同一个 skill 放到 `.agents/skills/<name>/SKILL.md`，用 `$<name>` 触发，体会一个 skill 跨两个工具。

## 验收 · 出师标准（可自检）
- [ ] skill 能被 **`/<name>` 显式触发**（evidence-explicit）。
- [ ] skill 能被 **匹配描述隐式触发**（evidence-implicit）。
- [ ] 正文是**工作流**（有分步 + 退出标准），不是说教长文。
- [ ] 你能口头说清 CLAUDE.md（常驻事实）/ skill（按需流程）/ hook（强制执行）/ MCP（接工具）各放什么。
> 全部打勾 = 通过 LAB-M03-01。回 `进度.md` 把 M03 的 `踩坑回填/出师通过` 更新（按 `START-HERE.md` 写回顺序）。

## 踩坑回填（遇到就记：现象 / 原因 / 解决）
-（留空）

## 主动回忆关卡（合上本文件答）
1. 你的 skill 为什么放进 skill 而不是写进 CLAUDE.md？从"加载方式"说一句。
2. T7 里两版 description 的触发成功率差在哪？说明了什么？
3. 你的工作流正文里，"验证即硬退出"那一条是什么？没有它会怎样？

## 延伸阅读（非完成本 lab 所必需）
- SRC-0215 CC skills https://code.claude.com/docs/en/skills.md
- SRC-0115 Codex skills https://developers.openai.com/codex/skills
- SRC-0005 Agent Skills（Addy）https://addyosmani.com/blog/agent-skills/
