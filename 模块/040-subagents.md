---
id: M04
title: Sub-agents（maker/checker）
type: module
status: doing
updated: 2026-06-15
source_refs: [SRC-0125, SRC-0225, SRC-0226, SRC-0126, SRC-0127, SRC-0227, SRC-0228, SRC-0229, SRC-0008, SRC-0009]
---

# M04 · Sub-agents（maker/checker）

## 一句话结论

**一个 loop 里最有用的结构，就是把"写的人"和"查的人"分开。** 写代码的那个模型给自己的作业打分太宽容；换一个有不同指令、有时甚至不同模型的 agent 去查，能抓住第一个 agent 自己"说服自己跳过"的问题。**一个你真信得过的 verifier，是你敢在无人值守时走开的唯一理由。**（SRC-0001, SRC-0008）

---

## 一、为什么重要：loop 在你不看时跑，"done" 是声明不是证明

无人值守的 loop = 无人值守地在犯错。maker 自评等于让它给自己的作业打分，必然偏松。所以你要一个**独立的 checker**：不同的指令、有时更强/不同的模型，专门挑刺。这样 loop 说的"我做完了"才有分量。（SRC-0001, SRC-0009）

> 一个隐藏彩蛋：Claude Code 的 `/goal`（M07）底层就是这套——一个**新的模型**判断 loop 是否完成，而不是那个干活的模型。**maker/checker 被用在了"停机判定"本身上。**（SRC-0001）

---

## 二、核心心智模型

### 1）maker/checker + 探索/实现/校验三分
最常见、也最值的分工：一个 agent 探索（explore）、一个实现（implement）、一个对照规格与测试校验（verify）。把"创作"和"评判"解耦，agent 就不能给自己的半成品盖章。（SRC-0001, SRC-0008, SRC-0009）

### 2）每个 subagent 有独立 context window —— 既隔离又省 context
subagent 不只是"多一个帮手"，它在**自己的 context 窗口**里干活，**只把摘要返回**给主 agent。所以那些会把主对话淹掉的搜索结果/日志/文件内容，都留在 subagent 自己的窗口里，主线 context 保持干净。（SRC-0225）

> 这把 M02（context 是稀缺资源）和本模块连起来了：**subagent 是 maker/checker 分工，也是 context 管理手段。**

### 3）两种粒度：subagent vs agent team —— 看 worker 之间要不要互相沟通
```mermaid
flowchart TB
    subgraph SA["Subagent（轻量·单会话内）"]
        M1["主 agent"] -->|spawn| W1["worker"]
        M1 -->|spawn| W2["worker"]
        W1 -->|只回摘要| M1
        W2 -->|只回摘要| M1
    end
    subgraph AT["Agent Team（重·独立会话）"]
        L["lead"] --- T1["teammate"]
        L --- T2["teammate"]
        T1 <-->|直接通信| T2
        TL["共享任务表 + 信箱"] --- L
        TL --- T1
        TL --- T2
    end
```
- **subagent**：在单个会话内 spawn，worker 之间**不互相说话**，只把结果回报给主 agent。token 更省（结果摘要回主线）。
- **agent team**（CC，实验性）：每个 teammate 是**独立的完整会话**，**彼此直接通信**、共享一个任务表，lead 协调。token 更贵。
- **判据**：worker 之间需要互相讨论/挑战 → agent team；只要结果回来 → subagent。（SRC-0226）

### 4）maker/checker 的环路
```mermaid
flowchart LR
    A["maker 起草<br/>(implement)"] --> B["checker 校验<br/>(不同指令/有时不同模型)"]
    B --> C{"对照规格+测试<br/>通过?"}
    C -->|否| A
    C -->|是| D["✅ 真·done<br/>(有证据，不是自我声明)"]
```

---

## 三、Claude Code 怎么做（SRC-0225, SRC-0226）

### Subagents（单会话内）
- **定义**：`.claude/agents/<name>.md`（项目）或 `~/.claude/agents/<name>.md`（用户），用 frontmatter `name` / `description` / `tools`（限定可用工具）/ `model`（可指定更便宜如 Haiku 控成本），正文是该 agent 的 system prompt。`/agents` 命令辅助创建。
- **触发**：Claude 按 `description` 把匹配的任务委派给它；它在独立 context 干完、**只回摘要**。
- **价值**：省 context、用工具白名单**强制约束**、跨项目复用、专精行为、用便宜模型控成本。可开启 subagent 自己的持久记忆（见 M02 记忆页）。

### Agent teams（跨会话协作，实验性）
- 需开 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`。lead 协调、teammates 各自独立 context、**彼此直接发消息**、共享任务表 + 信箱。
- 适合：并行评审（每人一个 lens）、竞争假设的对抗式 debug、跨层（前端/后端/测试各一人）。3–5 个最佳，token 显著更高。
- teammate 角色可复用 subagent 定义。多个后台会话用 **background agents / agent view**（SRC-0229）一屏管理。

## 四、Codex 怎么做（SRC-0125, SRC-0127）

- **定义**：TOML 文件，`.codex/agents/<name>.toml`（项目）或 `~/.codex/agents/<name>.toml`（用户）。
- **字段**：必需 `name` / `description` / `developer_instructions`（定义行为的核心指令）；可选 `model` / `model_reasoning_effort` / `sandbox_mode` / `mcp_servers` / `skills.config` / `nickname_candidates`。所以你的安全审查员可以是"强模型 + 高 reasoning effort"，探索员是"快的只读"。
- **触发**：只在你显式要求时 spawn，可**并行**跑多个，Codex 负责编排（spawn / 路由后续指令 / 等待 / 收尾），等所有结果齐了**汇总成一条回复**。
- **内置三个**：`default`（通用兜底）、`worker`（执行）、`explorer`（只读探索代码库）。
- **auto-review**（SRC-0127）：自动审查机制 = maker/checker 在 Codex 的产品化体现。

## 五、双工具对照表

| 维度 | Claude Code | Codex |
|---|---|---|
| 定义文件 | `.claude/agents/<name>.md`（frontmatter + 正文） | `.codex/agents/<name>.toml`（TOML） |
| 项目 / 用户 | `.claude/agents/` / `~/.claude/agents/` | `.codex/agents/` / `~/.codex/agents/` |
| 关键字段 | `name`/`description`/`tools`/`model` | `name`/`description`/`developer_instructions`（+`model`/`model_reasoning_effort`/`sandbox_mode`/`mcp_servers`） |
| 触发 | 按 description 自动委派 或显式 | 显式请求时 spawn，可并行 |
| 上下文 | 独立 context，只回摘要 | 独立，结果汇总成一条回复 |
| 内置角色 | （无固定内置） | `default` / `worker` / `explorer` |
| 多 agent 协作 | subagent（只回报）/ agent team（互相通信，实验性）/ background agents | subagent 并行 + 汇总 |
| 配置入口 | `/agents` | 直接写 TOML |

> 共同形状：**定义一个有 name+description+指令、可选模型/工具的专职 agent，按需委派、独立上下文、把校验和实现分开。** 两边一模一样，差别只在文件格式。

---

## 六、实操建议

1. **先有 checker，再谈走开**：无人值守 loop 的前提是有个你信得过的独立 verifier。先把它建起来。
2. **给 checker 不同的指令、有时不同的模型**：同一个模型用同样的指令查自己，约等于没查。让安全审查员用强模型高 effort，探索员用快的只读模型。
3. **并行评审用不同 lens**：评审一个 PR，spawn 三个分别盯 security / performance / test coverage，比一个 reviewer 顺序看更全（SRC-0226 用例）。
4. **竞争假设用对抗式 debate**：root cause 不明时，spawn 多个分别查不同假设、并**互相反驳**，活下来的理论更可能是真因（对抗能破除"锚定到第一个解释"）。
5. **subagent 烧更多 token**：每个 subagent 自己跑模型和工具，把第二意见花在"值得付钱"的地方，别滥用。3–5 个通常够，再多边际收益递减。
6. **选 subagent 还是 agent team**：只要结果回来 → subagent；worker 之间要讨论/挑战 → agent team。

---

## 七、常见误解

- **误解："让写代码的 agent 自己审一遍就行。"** 错。maker 给自己打分太宽松；要独立 checker（不同指令/模型）。
- **误解："subagent 越多越快。"** 错。协调开销 + token 线性增长 + 边际递减；3–5 个、任务切分清楚最有效。
- **误解："subagent 和 agent team 是一回事。"** 错。subagent 只回报给主 agent、彼此不通信；agent team 是独立会话、彼此直接通信、共享任务表。
- **误解："agent 说 done 就是做完了。"** 错。done 是**声明**不是**证明**；要 checker 拿出对照规格/测试的**证据**。

---

## 八、主动回忆关卡（合上文档，用自己的话答）

1. 为什么"让 maker 自己审"几乎等于没审？checker 该和 maker 有哪两点不同？
2. subagent 除了"分工"，还顺带解决了什么问题？（提示：和 M02 的 context 有关）
3. subagent 和 agent team 的核心区别是什么？给一个"该用 agent team"的场景。
4. `/goal` 的停机判定和本模块有什么关系？
5. 场景应用：你要让一个无人值守的夜间 loop 自动修 bug 并提 PR，且你早上能放心 merge。你会怎么安排 maker/checker（谁用什么模型、checker 校验什么、用 subagent 还是 agent team）？（答到 2 分以上算过理解关）

> 评分：0=答不出 / 1=要翻原文 / 2=能独立解释 / 3=能独立应用并讲失败模式。

## 九、出师标准（能力，不是"读完了"）
- [ ] 能讲清 maker/checker 为什么有效，以及 subagent vs agent team 的选择判据。
- [ ] 能在 CC（`.claude/agents/`）或 Codex（`.codex/agents/`）里定义一个带专门指令 + 限定工具/模型的 checker agent。
- [ ] 完成 `LAB-M04-01`：搭一个 maker→checker 的最小校验链，**实测** checker 能挡下一个 maker 自评会放过的问题。

## 十、关联 lab
- `LAB-M04-01`（见 `模块/040-subagents-lab.md`）

---

## 本模块依据来源
- SRC-0225 — Create custom subagents（CC）https://code.claude.com/docs/en/sub-agents.md
- SRC-0226 — Agent teams（CC）https://code.claude.com/docs/en/agent-teams.md
- SRC-0125 — Subagents（Codex）https://developers.openai.com/codex/subagents
- SRC-0127 — Auto-review（Codex）· SRC-0126 — Subagents 概念（Codex）· SRC-0229 — Agent view（CC）
- SRC-0008 — The code agent orchestra · SRC-0009 — Adversarial code review（Addy）
