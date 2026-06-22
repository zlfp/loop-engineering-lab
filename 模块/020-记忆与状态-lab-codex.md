---
id: LAB-M02-01-codex
module: M02
tool: codex
type: lab
status: todo
updated: 2026-06-16
source_refs: [SRC-0130, SRC-0131, SRC-0004]
required_env: [已安装并登录的 Codex]
---

# LAB-M02-01-codex · 用 Codex 给真实 repo 配好磁盘记忆，并实测零上下文续传

> 本 lab 自包含：只读本文件即可完成，**无需回翻任何学习 md**。这是 `LAB-M02-01`（CC 版）的 **Codex 版**。
> 🔒 红线：`AGENTS.md` / 进度文件里**绝不**写 API key / token / 密码。

## 目标（Why）
做完你能：(1) 用 Codex 的 `AGENTS.md` + 进度文件给一个项目配好"指令记忆 + 进度记忆"；(2) **亲手验证**一个全新 Codex 会话零上下文、只读磁盘就能复述规则与下一步；(3) 摸清 Codex `memories` 和 compaction 的边界，知道什么必须落盘。

## 真实场景
你每开一个新 Codex 会话都要重新解释"用什么包管理器、测试怎么跑、目录怎么放"。用"记忆三件套"一次性消掉这种重复，并验证它能跨会话接管。

## 内联上下文（做本练习需要知道的最小知识）
- **agent 失忆两层面**：① 新会话从空白 context 开始；② 会话内 context 满了自动压缩（compaction）。对策都是把"规则/进度"写到**磁盘**。
- **记忆三件套**：① 持久指令（你写）= Codex 的 `AGENTS.md`；② 自动学习（agent 写）= Codex `memories`；③ 进度/状态（你建，记"做到哪/下一步"）。断点续传主要靠 ①+③。
- **Codex `AGENTS.md`**：Codex **动手前先读它**，启动时构建一次"指令链"。层级：全局 `~/.codex/AGENTS.md`（+ `AGENTS.override.md` 优先）；项目级从 **git root 向下走到工作目录**、每目录最多取一个、越近越覆盖。大小到 `project_doc_max_bytes`（默认 **32 KiB**）截断。放"每次都该知道的事实"：构建/测试命令、约定、"永远做 X"。
- **Codex `memories`**：从过往 thread **自动生成、脱敏**后存 `~/.codex/memories/`，启用后自动注入未来会话；`/memories` 控制当前会话是否用/生成。**官方定位：必守团队规则放 `AGENTS.md`/签入文档；memories 只当"本地回忆层"，不是规则唯一来源。**
- **关键边界**：必须一直生效的规则要落 `AGENTS.md`；**只在对话里口头说的会丢**。必须每次强制执行的（如 commit 前跑 lint）要用 **hook**（M08），不是写进 `AGENTS.md` 就保证执行。

## 前置与检查命令
```bash
codex --version
git --version
mkdir -p ~/loop-lab/M02-01-codex && cd ~/loop-lab/M02-01-codex && git init   # 或用真实 repo
```

## 工作目录
你的真实项目根，或 `~/loop-lab/M02-01-codex/`。evidence 放工作目录。

## 任务清单（勾选即断点）
- [ ] **T1 写持久指令**：在 repo 根建 `AGENTS.md`，写"每次都该知道的"：构建/测试命令、目录约定、"永远做 X"。每条**具体可验证**（"用 2 空格缩进" > "格式化好"），整体别超 32 KiB。
- [ ] **T2 建进度记忆**：在 repo 根建 `进度.md`，至少含 `## 目标` / `## 已完成` / `## 当前断点(NEXT ACTION)`（写一句可直接执行的下一步）。
- [ ] **T3 层级体验**：在一个子目录再放一个 `AGENTS.md`（只写该子目录的约定）。理解"从 git root 向下、越近越覆盖、每目录最多一个"。记一句话到 `evidence-hierarchy.txt`。
- [ ] **T4 零上下文续传实测（最关键）**：完全新开一个 **Codex 会话**，不复述任何上下文，只发："只读本仓库的 `AGENTS.md` 和 `进度.md`，告诉我项目关键规则和下一步该干什么，不要问我。" 把回答存 `evidence-handoff.txt`。
- [ ] **T5 看 memories**：跑 `/memories`，看 Codex 自动记了什么 / 控制开关。理解它"自动生成+脱敏、本地、可关"。
- [ ] **T6 compaction 边界实验**：在对话里**只口头**给一条规则（如"以后回复结尾加 🍀"，不写进 `AGENTS.md`），让会话变长或触发压缩，看它是否还遵守；再把同一条写进 `AGENTS.md` 对比。体会"持久规则必须落盘"。存 `evidence-compaction.txt`。
- [ ] **T7 硬约束思考**：写下一条"必须每次执行"的约束（如 commit 前跑测试），在 `进度.md` 备注：它该用 **hook**（M08）实现，而非指望 `AGENTS.md`。

## 验收 · 出师标准（可自检）
- [ ] T4：全新 Codex 会话**仅凭 `AGENTS.md` + `进度.md`** 就能正确复述规则与下一步。
- [ ] T1：`AGENTS.md` 每条都具体可验证、整体 < 32 KiB。
- [ ] T6：你能说出"口头规则在 compaction 后是否还在"的实测结果，并解释为什么。
- [ ] 你能口头说清 Codex 的 `AGENTS.md`（必守规则）/ `memories`（本地回忆）/ 进度文件 / hook 各自定位与边界。
> 全部打勾 = 通过。回 `进度.md` 的「Codex 伴随 lab 进度」标记完成。

## 踩坑回填（遇到就记：现象 / 原因 / 解决）
-（留空）

## 主动回忆关卡（合上本文件答）
1. Codex `AGENTS.md` 的层级是从哪走到哪？谁优先级高——离工作目录近的还是远的？
2. `AGENTS.md` 和 `memories` 分别放什么？为什么 memories 不能当必守规则用？
3. 一条"每次 commit 前必跑 lint"，为什么不该只写进 `AGENTS.md`？该用什么？

## 延伸阅读（非完成本 lab 所必需）
- SRC-0130 Codex AGENTS.md https://developers.openai.com/codex/guides/agents-md
- SRC-0131 Codex Memories https://developers.openai.com/codex/memories
- SRC-0004 Long-running agents https://addyosmani.com/blog/long-running-agents/
