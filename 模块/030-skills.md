---
id: M03
title: Skills（固化项目知识）
type: module
status: doing
updated: 2026-06-15
source_refs: [SRC-0115, SRC-0215, SRC-0005, SRC-0007]
---

# M03 · Skills（固化项目知识）

## 一句话结论

**Skill = 把"一套可复用的工作流 / 项目知识"写成一个 `SKILL.md`，让 agent 不必每轮冷启从零重新推导你的项目。** 关键不是写一篇"参考百科"，而是写一段**可执行的工作流**（步骤 + 检查点 + 退出标准）。两个工具用的是**同一个开放标准**（`SKILL.md`），所以一个 skill 基本能跨工具用。（SRC-0215, SRC-0005）

---

## 一、为什么重要：skill 是"意图债"的还款

M02 讲过 agent 每轮失忆。失忆最贵的部分不是忘了代码，而是忘了**意图**——你为什么这么做、约定是什么、那个坑是怎么踩的。Addy 把这叫**意图债（intent debt）**：agent 冷启时碰到意图空洞，**会编一个自信的理由，这比承认"不知道"更糟**。而且这笔债以前只在新人 onboarding 时付一次，现在**每个会话、每个 agent 都要付一次**。（SRC-0007）

Skill 就是把意图/工作流**写在 agent 外面**的地方。没有 skill，loop 每轮从零重导你的整个项目；有了 skill，它**复利**——经验沉淀下来，越用越省。（SRC-0005）

---

## 二、核心心智模型

### 1）skill 是"工作流"，不是"参考文档"
Addy 的话最精炼：**"Process over prose. Workflows over reference."**（流程胜过散文，工作流胜过参考）。一篇 2000 字的"测试最佳实践"散文，agent 会读完然后**合理化地跳过实现**；一段"先写失败测试→再实现→跑通"的分步工作流，agent 会**产出证据**。skill 要给 agent **可执行的东西**，不是可朗诵的东西。（SRC-0005）

### 2）渐进式披露：按需加载，几乎不花 context
这是 skill 和 CLAUDE.md 的关键分工：
- **CLAUDE.md**：每次会话**全量常驻**加载（所以要 <200 行）——放"每次都该知道的事实"。
- **Skill**：只有**描述（description）常驻**，正文（body）**只在被用到时才进 context**——所以可以放很长的流程/参考，不用时几乎零成本。（SRC-0215）

> 一句话分工：**常驻的事实 → CLAUDE.md；按需的流程 → skill。**

### 3）触发靠 description：无聊但具体 > 聪明但模糊
skill 能不能在该用时被自动选中，几乎全看 description 写得好不好。两个工具都强调：**把关键用例和触发词前置（front-load）**，写清"该触发 / 不该触发"的边界。一个紧凑、具体、带触发词的"无聊"描述，胜过一个聪明笼统的描述。（SRC-0115, SRC-0215）

### 4）skill vs plugin：创作 vs 分发
**skill 是创作格式**（一个 `SKILL.md` 文件夹）；**plugin 是分发方式**（把若干 skill/connector 打包，让别人一键装）。本模块只讲创作，分发见 M06。（SRC-0005, SRC-0215）

```mermaid
flowchart TB
    Start["任务开始"] --> Desc["所有 skill 的 description 常驻 context（很短）"]
    Desc --> Match{"任务匹配某 skill 的 description？<br/>或你显式 /skill-name"}
    Match -->|是| Load["加载该 SKILL.md 正文<br/>（此刻才进 context）"]
    Match -->|否| Skip["不加载正文 → 零成本"]
    Load --> Exec["按其中的工作流步骤执行"]
```

### 5）该放哪？skill 在"四件套"里的位置
```mermaid
flowchart TB
    Q["想让 agent 记住/执行一件事"] --> A{"是'每次都该知道的事实'？"}
    A -->|是| CM["→ CLAUDE.md / AGENTS.md（常驻，M02）"]
    A -->|否| B{"是'按需触发的多步流程/知识'？"}
    B -->|是| SK["→ Skill（SKILL.md，按需加载）★本模块"]
    B -->|否| C{"是'必须在某时刻强制执行'？"}
    C -->|是| HK["→ Hook（M08）"]
    C -->|否| MCP["→ 接外部工具？→ MCP/Connector（M06）"]
```

---

## 三、Claude Code 怎么做（SRC-0215）

- **格式**：建一个 `SKILL.md`，写指令；Claude 把它加进工具箱，相关时自动用，或你 `/skill-name` 显式调用。
- **存储**：项目 `.claude/skills/<name>/SKILL.md`、个人 `~/.claude/skills/`、或随 plugin 分发。
- **frontmatter**：`name`、`description`（必需）；可选 `allowed-tools`（限定该 skill 能用的工具）、`disable-model-invocation: true`（只允许你手动 `/name` 触发、不让模型自动选）。
- **自定义命令已并入 skills**：`.claude/commands/deploy.md` 和 `.claude/skills/deploy/SKILL.md` 都生成 `/deploy`，等价；老的 `commands/` 仍可用，skill 多了"支撑文件目录 + 自动触发 + 调用控制"。
- **遵循开放标准** [agentskills.io](https://agentskills.io)，跨工具通用；CC 额外扩展：调用控制、在 subagent 里跑 skill、动态注入上下文。
- **何时建**：当你反复把同样的指令/清单/多步流程粘进 chat，或 CLAUDE.md 里某段从"事实"长成了"流程"——就抽成 skill。

## 四、Codex 怎么做（SRC-0115）

- **格式**：`SKILL.md`，frontmatter 必需 `name` + `description`；可选 `agents/openai.yaml`（UI 元数据/配置）。
- **目录**：`SKILL.md`（必需）+ 可选 `scripts/`（可执行代码）、`references/`（文档）、`assets/`（模板资源）。
- **调用**：显式 `$skill-name` 或 `/skills`；隐式——Codex 按任务是否匹配 description 自动选。
- **存储**（按优先级发现）：`$CWD/.agents/skills` → 父目录/仓库根 `.agents/skills` → `$HOME/.agents/skills` → `/etc/codex/skills` → 内置。
- **描述写法**：**前置关键用例和触发词**，"即使描述被缩短也还能匹配上"。

## 五、双工具对照表

| 维度 | Claude Code | Codex |
|---|---|---|
| 文件 | `SKILL.md`（+ 支撑文件目录） | `SKILL.md`（+ `scripts/`/`references/`/`assets/`/`agents/openai.yaml`） |
| frontmatter | `name`/`description`（+ `allowed-tools`/`disable-model-invocation`） | `name`/`description` |
| 项目内存储 | `.claude/skills/<name>/` | `.agents/skills/<name>/` |
| 个人存储 | `~/.claude/skills/` | `~/.agents/skills/` |
| 显式调用 | `/skill-name` | `$skill-name` 或 `/skills` |
| 隐式调用 | 模型按 description 自动 | 同 |
| 加载方式 | 渐进披露：描述常驻、正文按需 | 同（开放标准一致） |
| 标准 | agentskills.io 开放标准 | 同标准 |

> 结论：**格式几乎一致**，一个写好的 skill 基本可跨两个工具用——这正是博客"形状与工具无关"的最佳例证。

---

## 六、实操建议

1. **何时抽成 skill**：反复粘的指令/清单/多步流程；或 CLAUDE.md 里某段已从"事实"长成"流程"（流程归 skill，事实留 CLAUDE.md）。
2. **写成工作流，不写说教**：给"步骤 + 检查点 + 退出标准（怎样才算做完）"，而不是一篇道理。Addy 的五个承重模式（SRC-0005）：
   - **反合理化表**：预先写好"agent 常找的借口 + 反驳"。
   - **验证即硬退出**：要具体证据，"看起来对"不算完成。
   - **渐进披露**：每阶段只加载相关 skill，省 token。
   - **范围纪律**：只动被要求动的（决定能不能合并）。
   - **把资深工程实践编码**：测试金字塔、原子提交、trunk-based 等写成可移植的流程。
3. **description 当成"触发器"写**：前置触发词、写清该/不该触发的边界。建好后用一句匹配的自然语言验证它会被自动选中。
4. **记住承重的一句**：资深工程"**大多是不出现在 diff 里的那部分**"（规格、测试、评审、范围纪律）——agent 默认会跳过，除非 skill 的脚手架让它**跳不过去**。（SRC-0005）

---

## 七、常见误解

- **误解："skill 就是项目的参考百科。"** 错。skill 是**工作流**（可执行的步骤），不是参考文档。散文产生合理化，流程产生证据。
- **误解："description 写得越漂亮越聪明越好。"** 错。**越具体、越无聊、越带触发词**越容易被正确触发。
- **误解："什么都往 CLAUDE.md 塞。"** 错。每次都要的事实才进 CLAUDE.md（常驻）；按需的多步流程进 skill（不用时零成本）。
- **误解："skill 和 plugin 是一回事。"** 错。skill 是创作格式，plugin 是分发方式（M06）。

---

## 八、主动回忆关卡（合上文档，用自己的话答）

1. 一句话说清 skill 和 CLAUDE.md 的分工，各自的加载方式有何不同？
2. "意图债"是什么？为什么对每轮失忆的 agent 来说它比技术债更贵？skill 怎么还这笔债？
3. "Process over prose"——为什么一篇"测试最佳实践"长文常常没用，而一段分步工作流有用？
4. skill 的 description 该怎么写才容易被自动触发？举一个"好描述"和一个"坏描述"。
5. 场景应用：你团队每次发布前有 6 步检查清单，经常被 agent 漏做几步。你会把它做成 skill 还是写进 CLAUDE.md？description 怎么写？body 怎么保证它不跳步？（答到 2 分以上算过理解关）

> 评分：0=答不出 / 1=要翻原文 / 2=能独立解释 / 3=能独立应用并讲失败模式。

## 九、出师标准（能力，不是"读完了"）
- [ ] 能说清 CLAUDE.md / skill / hook / MCP 各自该放什么（用第二张图）。
- [ ] 能为一个真实重复任务写出一个**工作流型**（非说教型）的 `SKILL.md`，description 含明确触发词。
- [ ] 完成 `LAB-M03-01`：建一个 skill，**实测**它能被显式 `/name` 和隐式（匹配描述）两种方式触发。

## 十、关联 lab
- `LAB-M03-01`（见 `模块/030-skills-lab.md`）

---

## 本模块依据来源
- SRC-0215 — Extend Claude with skills https://code.claude.com/docs/en/skills.md
- SRC-0115 — Codex Skills https://developers.openai.com/codex/skills
- SRC-0005 — Agent Skills（Addy）https://addyosmani.com/blog/agent-skills/
- SRC-0007 — The intent debt（Addy）https://addyosmani.com/blog/intent-debt/
