---
id: LAB-M03-01-codex
module: M03
tool: codex
type: lab
status: todo
updated: 2026-06-16
source_refs: [SRC-0115, SRC-0005, SRC-0007]
required_env: [已安装并登录的 Codex]
---

# LAB-M03-01-codex · 用 Codex 写一个能被触发的"工作流型"skill

> 本 lab 自包含：只读本文件即可完成，**无需回翻任何学习 md**。这是 `LAB-M03-01`（CC 版）的 **Codex 版**。
> 🔒 红线：`SKILL.md` 里**绝不**写 API key / token / 密码；要用密钥只写环境变量名。

## 目标（Why）
做完你能：(1) 在 Codex 里写出一个**工作流型**（非说教型）的 `SKILL.md`；(2) **亲手验证**它能被「显式 `$name` / `/skills`」和「隐式（匹配描述）」两种方式触发；(3) 体会"流程 > 说教"、"description 是触发器"；(4) 知道 Codex skill 的存放路径与 CC 的差异。

## 真实场景
你有个**多步重复任务**（发布前检查、"先写失败测试再实现"、PR 自查），Codex 经常漏步或跳步。用 skill 把流程焊成它跳不过去的步骤。

## 内联上下文（做本练习需要知道的最小知识）
- **skill = 一个 `SKILL.md`**：frontmatter 必需 `name` + `description`（决定何时被隐式选中）+ 正文（给 agent 的指令）；可带 `scripts/`、`references/`、`assets/`，以及可选 `agents/openai.yaml`（UI 元数据）。
- **Codex 存放路径**（按优先级发现）：`$CWD/.agents/skills/<name>/SKILL.md` → 父目录/仓库根 `.agents/skills` → `$HOME/.agents/skills` → `/etc/codex/skills` → 内置。**注意：是 `.agents/skills`，不是 `.codex/...`**（这点和 CC 的 `.claude/skills` 也不同）。
- **两种触发**：① 显式 `$skill-name` 或 `/skills`；② 隐式——Codex 按任务是否匹配 description 自动选。
- **渐进披露**：description 常驻、正文按需加载——所以 skill 可写得长、不费日常 context。
- **写法铁律**：写**工作流**（步骤 + 检查点 + 退出标准），不写说教长文。description **前置触发词**、写清"该/不该触发"，"即使描述被缩短也能匹配上"。
- **退出标准（verification as hard exit）**：流程里要有一条"必须拿出具体证据才算完成"，"看起来对"不算完。

## 前置与检查命令
```bash
codex --version
git --version
mkdir -p ~/loop-lab/M03-01-codex && cd ~/loop-lab/M03-01-codex && git init   # 或用真实 repo
```

## 工作目录
你的真实 repo，或 `~/loop-lab/M03-01-codex/`。evidence 放工作目录。

## 任务清单（勾选即断点）
- [ ] **T1 选任务**：挑一个你真重复的**多步**任务（如"发布前检查"）。一句话写下它的"完成标准"。
- [ ] **T2 建 skill 骨架**：`mkdir -p .agents/skills/<name>` 并建 `.agents/skills/<name>/SKILL.md`。
- [ ] **T3 写 frontmatter**：`name` + `description`。description **前置触发词**、明确"该/不该触发"。先写一版**具体无聊**的。
- [ ] **T4 写工作流正文**：分步骤（`1. … 2. …`）、每步可检查、**结尾一条"验证即硬退出"**（要具体证据）。**不要**写成一篇道理。
- [ ] **T5 显式触发**：在该目录启动 Codex，用 `$<name>`（或 `/skills` 选它），看它是否按你的步骤跑。存 `evidence-explicit.txt`。
- [ ] **T6 隐式触发**：新发一句**匹配 description** 的自然语言任务（别提 skill 名），看 Codex 是否自动选中它。存 `evidence-implicit.txt`。
- [ ] **T7 描述对比**：把 description 改成"聪明但模糊"的一版，重试 T6，对比是否还会被自动触发。记结论（体会"无聊具体 > 聪明模糊"）。
- [ ] **T8（可选·跨工具体感）**：把同一个 skill 复制到 CC 的 `.claude/skills/<name>/SKILL.md`，用 `/<name>` 触发，体会**同一个 `SKILL.md` 开放标准跨两个工具**——只有存放路径和显式调用符号不同。

## 验收 · 出师标准（可自检）
- [ ] skill 能被 **`$<name>` / `/skills` 显式触发**（evidence-explicit）。
- [ ] skill 能被 **匹配描述隐式触发**（evidence-implicit）。
- [ ] 正文是**工作流**（有分步 + 退出标准），不是说教长文。
- [ ] 你能说出 Codex skill 路径（`.agents/skills`）与 CC（`.claude/skills`）的差异，以及"为什么同一个 `SKILL.md` 能跨工具"。
> 全部打勾 = 通过。回 `进度.md` 的「Codex 伴随 lab 进度」标记完成。

## 踩坑回填（遇到就记：现象 / 原因 / 解决）
-（留空）

## 主动回忆关卡（合上本文件答）
1. Codex skill 放在哪个目录？和 CC 差在哪？为什么同一个 `SKILL.md` 两个工具都能用？
2. T7 两版 description 的触发成功率差在哪？说明了什么？
3. 你正文里的"验证即硬退出"是什么？没有它会怎样？

## 延伸阅读（非完成本 lab 所必需）
- SRC-0115 Codex skills https://developers.openai.com/codex/skills
- SRC-0005 Agent Skills（Addy）https://addyosmani.com/blog/agent-skills/
- SRC-0007 The intent debt（Addy）https://addyosmani.com/blog/intent-debt/
