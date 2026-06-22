---
id: M07
title: Automations/调度/Loop 控制
type: module
status: doing
updated: 2026-06-16
source_refs: [SRC-0201, SRC-0202, SRC-0203, SRC-0101, SRC-0204, SRC-0107, SRC-0102]
---

# M07 · Automations / 调度 / Loop 控制（loop 的心跳）

## 一句话结论

**到这里你的 loop 有了记忆、技能、分工、隔离、外部工具——但它还得有人按"下一轮开始"的按钮，那个人不该是你。Automations / 调度 / Loop 控制就是给 loop 装上自动心跳：把"下一轮何时开始"和"到什么条件才停"这两个旋钮交给机器。** 记住一句：**调度决定 loop 何时心跳，停机条件决定 loop 何时收手——这是两个独立的旋钮，别混为一谈。** CC 把这两件事拆成清晰的命令（`/loop` 管节拍、`/goal` 管停机、routines / Desktop task 管"无人值守地跑"）；Codex 用 **Automations** 做定时发现+triage、用 `/goal` 做目标跟踪，但**自动判停续轮这块比 CC 弱、需你自己补**（见 §五诚实差异）。（SRC-0201, SRC-0202, SRC-0203, SRC-0101）

---

## 一、为什么重要：没有心跳的 loop，每一轮都得你亲手点火

前六个模块把 loop 的"身体"搭齐了：记忆（M02）让它跨轮不失忆、skill（M03）固化知识、subagent（M04）分工校验、worktree（M05）并行隔离、MCP（M06）接真实工具。但它还缺最后一样东西——**自己开始下一轮的能力**。只要"再跑一次"这个动作要你回车，loop 就只是一个反应快的助手，不是一台自动运转的机器。Loop Engineering 的关键跃迁正是在这里：从"我 prompt agent"变成"我设计一个会自己 prompt agent 的 loop"。（SRC-0001）

这一步要解决的其实是两个独立问题，初学者最常把它们糊在一起：

1. **下一轮什么时候开始？**（调度 / 触发）——固定间隔轮询？某个事件（PR 打开、告警触发）推一下？还是上一轮一结束就接着干？
2. **到什么条件才停？**（停机判定）——跑固定次数？跑到"测试全绿"这种可验证状态成立？还是到期自动熄火？

把这两个旋钮分开拧，你才能拼出对的形状：盯一个还没好的构建 → 固定间隔轮询（`/loop 5m`）；把一个模块迁移到新 API 直到全部编译通过 → 目标驱动、模型判停（`/goal`）；每天早上 triage issue → 无人值守的云端定时任务（routines / Automations）。（SRC-0201, SRC-0202, SRC-0203）

---

## 二、核心心智模型

### 1）loop 的心跳 = 两个独立旋钮：何时开始 × 何时停止
```mermaid
flowchart LR
    TRIG["旋钮A · 何时开始下一轮<br/>(调度/触发)"] --> RUN["跑一轮 agent"]
    RUN --> STOP{"旋钮B · 停了吗?<br/>(停机判定)"}
    STOP -->|否| TRIG
    STOP -->|是| END["收手"]
```
- **旋钮A（调度/触发）**：时间到（cron/间隔）、事件来（API/GitHub/webhook）、或上一轮结束即续。
- **旋钮B（停机判定）**：固定次数 / 到期 / 可验证条件成立 / 你按停。
- **两个旋钮正交**：同一个"何时开始"可以配不同"何时停"。混淆它们 = 要么 loop 永不停（烧钱），要么停得太早（活没干完）。

### 2）调度的三个维度：跑在哪 · 谁触发 · 要不要你在场
```mermaid
flowchart TB
    Q["我要 loop 自动跑"] --> A{"机器关机也要跑?"}
    A -->|要| CLOUD["云端托管<br/>CC: routines / Codex: 云 automation"]
    A -->|不要, 本机够| B{"要会话一直开着吗?"}
    B -->|不用开会话, 后台定时| LOCAL["本机定时任务<br/>CC: Desktop task / Codex: project automation"]
    B -->|就在当前会话里轮询| INSESSION["会话内节拍<br/>CC: /loop / Codex: thread automation"]
```
判据：**要不要机器关机也继续** → 云端；**要不要访问本地文件/工具** → 本机；**只是当前会话里盯个状态** → 会话内 `/loop`。（SRC-0201, SRC-0203, SRC-0204）

### 3）固定节拍 vs 目标驱动：`/loop` 和 `/goal` 不是一回事
```mermaid
flowchart TB
    subgraph LOOP["/loop · 固定节拍 (轮询)"]
        L1["时间到 → 跑一轮"] --> L2["你按 Esc / 7天到期 才停"]
    end
    subgraph GOAL["/goal · 目标驱动 (跑到达标)"]
        G1["上一轮结束 → 独立小模型判: 条件成立?"] --> G2["否→再跑一轮 / 是→自动停"]
    end
```
- **`/loop`**：靠**时间**推动，适合"等一个外部状态变化"（构建、CI、PR）。它不知道活干完没，要么你停、要么到期。
- **`/goal`**：靠**条件**推动，适合"有可验证终点的实质工作"（迁移到测试全绿、拆文件到每个 < N 行）。每轮后由一个**独立的小快模型**读对话判断条件成立没——判停的"checker"和干活的"maker"是两个模型（这正是 M04 maker/checker 思想用在停机判定本身）。（SRC-0201, SRC-0202）

---

## 三、Claude Code 怎么做（SRC-0201, SRC-0202, SRC-0203, SRC-0204）

### A. 会话内节拍：`/loop`（旋钮A=间隔，旋钮B=你/到期）
`/loop` 是个内置 skill，在会话**开着**时按节拍重跑 prompt。给什么参数决定行为（真语法）：

| 你给的 | 例子 | 行为 |
|---|---|---|
| 间隔 + prompt | `/loop 5m check the deploy` | 固定 cron 节拍跑你的 prompt |
| 只给 prompt | `/loop check CI and address review comments` | Claude 每轮**自选间隔**（1分钟~1小时，看情况动态收放）|
| 只给间隔 / 都不给 | `/loop` | 跑内置维护 prompt（或你的 `loop.md`）|

- **间隔单位**：`s/m/h/d`；秒向上取整到分钟（cron 最小粒度1分钟）；`7m`/`90m` 这种会四舍五入到最近合法步长并告诉你。
- **自选间隔模式**：省掉间隔，Claude 每轮按观察动态决定下次延迟（构建在跑就短等、PR 静默就长等），并打印延迟和理由；它能在"任务可证完成"时**自己不再排下一轮**而结束。
- **把命令当 prompt**：`/loop 20m /review-pr 1234` 每轮重跑一个 saved skill/command。
- **默认 prompt 可定制**：`.claude/loop.md`（项目级，优先）或 `~/.claude/loop.md`（用户级）替换内置维护 prompt；纯 markdown，>25000 字节会截断；运行中改它下一轮生效。
- **停**：等待下一轮时按 **`Esc`** 清掉待触发。固定间隔会一直跑到你停或 **7天自动过期**（过期前再跑最后一次然后自删）。
- **底层工具**：`CronCreate`（5字段 cron + prompt + 是否重复）/ `CronList` / `CronDelete`（按8位ID删）；一个会话最多 50 个任务。也可一句话排一次性提醒（"3pm 提醒我推 release 分支"=单次自删任务）。
- **硬限制**：任务**只在 Claude Code 运行且空闲时**触发；关终端/退会话就停；错过的不补跑；新开对话清空（`--resume`/`--continue` 可恢复未过期的）。

### B. 跑到达标：`/goal`（旋钮A=上轮结束即续，旋钮B=独立小模型判停）
`/goal <条件>` 设一个完成条件，Claude 跨轮一直干到条件成立，**每轮结束由默认 Haiku 的小快模型判断条件是否满足**——不成立就自动再开一轮并把"为什么没成立"作为下一轮指引，成立则自动清除目标。（SRC-0202）

```text
/goal all tests in test/auth pass and the lint step is clean
```
- **设目标即开跑**：不用再发 prompt；运行时有 `◎ /goal active` 指示和耗时。
- **写好条件的三要素**：① 一个可测的终态（测试结果/退出码/文件数/空队列）；② 明确的验证方式（"`npm test` exits 0"）；③ 不可破坏的约束（"不改其它测试文件"）。条件≤4000字符；想兜底加 "or stop after 20 turns"。
- **关键限制**：评估器**只读 Claude 已经在对话里 surface 出来的内容**，不自己跑命令/读文件——所以条件必须是"Claude 的输出能证明"的（让它把测试结果打到对话里）。
- **查/清**：`/goal`（无参）看条件、耗时、已评估轮数、token、最近判定理由；`/goal clear`（别名 stop/off/reset/none/cancel）提前清。
- **无头**：`claude -p "/goal CHANGELOG.md has an entry for every PR merged this week"` 一次调用跑到完成；Ctrl+C 中断。
- **本质**：`/goal` 是一个 **session 级 prompt-based Stop hook 的包装**（Stop hook 见 M08）。需要工作区已信任（评估器属 hooks 系统）。

> **三种"让会话自己接着跑"怎么选**（CC 官方对比）：`/goal`=上轮结束即续、模型判条件成立才停；`/loop`=时间到才续、你停或它判完成；**Stop hook**=上轮结束即续、你的脚本/prompt 决定停（最灵活，归 M08）。（SRC-0202）

### C. 无人值守：routines（云端） & Desktop task（本机）
两者都让 loop **不靠你开着会话**地跑，区别在跑在哪：

- **routines（云端托管，`/schedule`）**：跑在 Anthropic 云上，**机器关机也继续**。一个 routine = prompt + 仓库 + connector，可挂三类触发：**Scheduled**（cron，最小间隔1小时）/ **API**（POST 到 `/fire` 端点带 bearer token，body 可带 `text` 注入运行时上下文如告警体）/ **GitHub**（`pull_request.*` / `release.*` 事件 + 过滤器）。每次 **fresh clone**（拿不到你本地未提交的改动），默认只能 push 到 `claude/` 前缀分支。connector = 你 claude.ai 账号上的 integrations（本地 `claude mcp add` 的不算，要么加成 connector 要么写进提交的 `.mcp.json`）。`/schedule` / `/schedule list|update|run` 在 CLI 管理（CLI 只能建 Scheduled 触发，API/GitHub 触发去 web 配）。
- **Desktop scheduled task（本机）**：跑在你机器上、**直接访问本地文件和工具**，但只在 app 开着且电脑醒着时触发（睡眠跳过，可设"Keep computer awake"；醒来后对7天内错过的只补跑最近一次）。Desktop **Routines** 页 → New routine → **Local**；配 Name / Instructions（含权限模式+模型选择器）/ Schedule（Manual/Hourly/Daily/Weekdays/Weekly，最小间隔1分钟）/ 工作目录 / 是否 worktree 隔离。每个任务有自己的权限模式（Ask 模式下缺权限会卡住等你批，建议建完点 Run now 把要用的工具设"always allow"）。prompt 存 `~/.claude/scheduled-tasks/<name>/SKILL.md`；任务还能用 `update_scheduled_task` MCP 工具**改自己的日程**。

**三种调度速记**（CC 官方对比表，背下来）：

| | Cloud（routines） | Desktop task | `/loop` |
|---|---|---|---|
| 跑在 | Anthropic 云 | 你的机器 | 你的机器 |
| 机器关机也跑 | ✅ 否需开机 | ❌ 需开机 | ❌ 需开机 |
| 需开着会话 | 否 | 否 | **是** |
| 访问本地文件 | 否（fresh clone） | ✅ 是 | ✅ 是 |
| 触发方式 | schedule/API/GitHub | schedule | 会话内节拍 |
| 权限提示 | 无（全自主跑）| 可按任务配 | 继承会话 |
| 最小间隔 | 1 小时 | 1 分钟 | 1 分钟 |

---

## 四、Codex 怎么做（SRC-0101, SRC-0107）

### A. Automations：定时发现 + triage（Codex 调度的主力）
**Automations** 是 Codex 后台跑重复任务的机制：定时跑一个 prompt，**有发现就进 Triage inbox、没发现自动归档**。（SRC-0101）
- **三种范围**：standalone / project-scoped / **thread automation**（挂在当前线程；**支持分钟级间隔**——这就是 Codex 版的"会话内活跃 loop"，对应 CC 的 `/loop`）。
- **日程**：内置 daily / weekly，或自定义 cron。
- **环境**：git 仓可选本地项目目录或独立 **worktree**（隔离未完成的活）；非版本控制项目直接在项目目录跑；模型 + reasoning effort 可默认或显式选。
- **调 skill**：automation 的 prompt 里用 **`$skill-name`** 触发 skill（如 `$recent-code-bugfix` + "查我过去24h的提交"）。
- **结果去向**：Triage inbox 里可筛"全部 automation 运行 / 仅未读"；无发现的自动归档——这就是它的"停机"哲学：**默认静默，只在有料时打扰你**。
- **安全**：继承 sandbox mode——**read-only**（改文件/联网即失败）/ **workspace-write**（限工作区）/ **full access**（可改文件、跑命令、联网且不问，"elevated risk"）；管理员可用 `requirements.toml` 强制约束。project-scoped automation 需本机开机 + Codex 在跑。

### B. `/goal`：目标跟踪（注意它和 CC 的 `/goal` 不是同一种东西）
Codex CLI 也有 **`/goal <objective>`**：给当前线程设一个持久目标，Codex 在长任务里跟踪它；`/goal pause` / `/goal resume` / `/goal clear`，上限同为 4000 字符。（SRC-0107）
- **配套**：`/plan`（先出执行策略再实现）、`/approve`（对被自动审查拦下的动作放行一次重试）、`/status`（看模型/审批策略/可写根/剩余 token）、`/diff`、`/compact`、`/fork`（克隆线程并行探索）。

---

## 五、诚实差异：Codex 的"跑到达标自动续轮"比 CC 弱

这是本模块最该记的工具差异，别被名字一样的 `/goal` 骗了：

- **CC 的 `/goal`** 自带一个**独立小模型每轮判停 + 自动开下一轮**的闭环——它真的会"无人值守地干到条件成立"。（SRC-0202）
- **Codex 的 `/goal`** 是**持久目标跟踪**：它把目标记在线程里供 Codex 参考，但 **Codex 官方明说：没有内置的 loop-until-success / 自主迭代命令，`/goal` 是最接近的持久任务跟踪机制**。（SRC-0107）也就是说"自动判停 + 自动续轮"这层在 Codex 这边要你自己补——靠 thread automation 的分钟级重跑、或把判停逻辑写进 prompt/skill、或用 Codex hooks（M08）。
- **Workflows**：Codex 文档里 `workflows` 更多是一组**使用模式示例**（解释代码库 / 修 bug 紧循环 / 截图建原型 / 委派云端重构等），不是一个像 Automations 那样可配置的调度原语；做 loop 调度别指望它，认准 **Automations**。（SRC-0102）

> 这正是 Loop Engineering 的核心论点的反例校验：**"形状（调度+停机两旋钮）与工具无关，但每个工具把旋钮做到的成熟度不同。"** 设计 loop 时先想清形状，再看你的工具把哪个旋钮做成了一键、哪个要你手搓。

---

## 六、双工具对照表

| 维度 | Claude Code | Codex |
|---|---|---|
| 会话内节拍（轮询） | `/loop [间隔] [prompt]`（间隔/动态/默认三态）| **thread automation**（分钟级间隔）|
| 跑到可验证条件成立 | `/goal <条件>`：独立小模型每轮判停 + 自动续轮 ✅ | `/goal`：仅目标跟踪，**无自动判停续轮**（需自补）|
| 一次性提醒 | 自然语言（"3pm 提醒我…"）→ 单次自删任务 | one-off automation |
| 本机无人值守定时 | Desktop scheduled task（Routines→Local，最小1分钟）| project-scoped automation（需本机开机）|
| 云端无人值守（关机也跑）| routines（`/schedule`，最小1小时）| —（automation 主要绑本机/线程）|
| 事件触发 | routines 的 GitHub / API(`/fire`) 触发 | Automation 以 cron 为主（事件触发弱）|
| 调度的最小间隔 | 云1小时 / 本机1分钟 / `/loop` 1分钟 | thread automation 分钟级 / cron |
| 结果去向 | 新 session（sidebar）| **Triage inbox**（无发现自动归档）|
| 默认 prompt | `.claude/loop.md` / `~/.claude/loop.md` | automation 各自的 prompt |
| 在 loop 里调 skill | prompt 里引用 / `/loop … /command` | prompt 里 `$skill-name` |
| 停 | `Esc`（/loop）/ `/goal clear` / 7天过期 | `/goal clear`、归档、按范围停 |

> 共同形状：**调度（何时开始）+ 停机（何时收手）两个正交旋钮 + "无发现就别打扰我"的 triage 文化。** 差别在成熟度：CC 把"跑到达标自动续轮"做成了 `/goal` 一键，Codex 这层要你自己拼。

---

## 七、实操建议

1. **先分清你要的是"轮询"还是"达标"**：等外部状态变化（构建/CI/PR）用 `/loop`；有可验证终点的实质工作用 `/goal`（CC）。选错旋钮 = loop 要么空转烧钱、要么没干完就停。（SRC-0201, SRC-0202）
2. **`/goal` 的条件写成"它的输出能自证"**：评估器不跑命令、只读对话，所以要让 agent 把测试结果/退出码打到对话里，再让条件去判。加 "or stop after N turns" 兜底防失控。（SRC-0202）
3. **给每个自动 loop 装"过期/上限"**：`/loop` 有 7 天硬过期；`/goal` 自己加 turn 上限；routines 看日运行配额。**没有上限的自动 loop = 没有刹车的车。**（SRC-0201）
4. **按"要不要关机也跑 / 要不要碰本地文件"选调度层**：关机也跑→routines（云）；要本地文件/工具→Desktop task 或 Codex project automation；只在会话里盯→`/loop` / thread automation。（SRC-0203, SRC-0204）
5. **无人值守 = 放大权限风险，先收紧再放开**：routines 全自主跑（无权限提示）、只给它需要的 connector、默认 push 到 `claude/` 分支别开全量；Codex automation 默认用 read-only / workspace-write，**确有必要才 full access**。密钥永远走环境变量（呼应 §密钥红线 / M06）。（SRC-0203, SRC-0101）
6. **拥抱 triage 文化**："无发现就自动归档 / 静默"是对的默认——让 loop 只在有料时打扰你，否则你会被自己的自动化淹没。（SRC-0101）
7. **Codex 想要"跑到达标"就自己拼**：thread automation 分钟级重跑 + 把"判停条件"写进 prompt/skill（甚至用 hooks，M08），补上 Codex `/goal` 缺的自动续轮。（SRC-0107）

---

## 八、常见误解

- **误解："`/loop` 和 `/goal` 差不多。"** 错。`/loop` 靠**时间**推、不知道活干完没；`/goal` 靠**条件**推、独立小模型判停。一个是轮询、一个是达标。（SRC-0201, SRC-0202）
- **误解："`/goal` 会自己去跑测试验证条件。"** 不会。评估器只读 Claude 已 surface 到对话里的内容，不跑命令、不读文件——条件必须由 agent 的输出自证。（SRC-0202）
- **误解："routines 能看到我本地的改动。"** 看不到。它每次 fresh clone，拿不到未提交改动，也默认只 push `claude/` 分支。要本地文件用 Desktop task。（SRC-0203, SRC-0204）
- **误解："Codex 的 `/goal` 和 CC 的一样会自动干到达标。"** 不一样。Codex `/goal` 只是目标跟踪，官方明说没有内置 loop-until-success；自动判停续轮要你自己补。（SRC-0107）
- **误解："自动 loop 设好就不用管了。"** 危险。无人值守放大权限与失控风险——必须配过期/上限、最小权限、最窄 connector、worktree/分支隔离，并定期看它真干了啥（routines 的绿灯只代表会话没崩，不代表任务成功）。（SRC-0203）
- **误解："Codex Workflows 是用来配调度 loop 的。"** 不是。它更像一组使用模式示例；Codex 的调度原语是 **Automations**。（SRC-0102, SRC-0101）

---

## 九、主动回忆关卡（合上文档，用自己的话答）

1. loop 的"心跳"有哪两个**正交**旋钮？各举一个 CC 命令/机制。把它们混在一起会出什么问题？
2. `/loop` 和 `/goal` 分别靠什么推动下一轮、靠什么停？各自最适合哪类任务？
3. `/goal` 的评估器有个关键限制——它**不做**什么？这对你"怎么写条件"有什么直接影响？
4. CC 三种调度（routines / Desktop task / `/loop`）在"机器关机也跑 / 访问本地文件 / 需不需要开着会话"上各是什么？给一个只适合 routines、一个只适合 Desktop task 的场景。
5. Codex 的 `/goal` 和 CC 的 `/goal` 最大差异是什么？如果你在 Codex 里想要"跑到测试全绿自动停"，你会怎么拼？
6. 场景应用：你要让 loop **每天早上**自动 triage 团队昨晚新开的 GitHub PR（打标签、留审查意见、汇总到 Slack），且**你笔记本是关着的**。用 CC 你会用哪种调度、挂哪种触发、connector 怎么处理、怎么把权限和分支收紧到安全？再说一句：同样的事用 Codex 会卡在哪、怎么变通？（答到 2 分以上算过理解关）

> 评分：0=答不出 / 1=要翻原文 / 2=能独立解释 / 3=能独立应用并讲失败模式。

## 十、出师标准（能力，不是"读完了"）
- [ ] 能讲清**调度（何时开始）与停机（何时收手）是两个正交旋钮**，并为给定任务选对组合（轮询 vs 达标）。
- [ ] 能用 CC `/loop`（三种参数形态 + `Esc` 停 + 7天过期）跑一个会话内轮询 loop，并用 `/goal` 跑一个"到可验证条件成立自动停"的 loop，且会写经得起评估器的条件。
- [ ] 能按"关机也跑 / 碰本地文件 / 触发方式"在 routines / Desktop task / `/loop` 间做对选择，并说清无人值守的权限/分支/过期三道刹车。
- [ ] 能说清 Codex Automations（范围 / triage inbox / `$skill` / sandbox 模式）以及 Codex `/goal` 相对 CC 的差异与变通。
- [ ] 完成 `LAB-M07-01`（CC 版）或 `LAB-M07-01-codex`（Codex 版）。

## 十一、关联 lab
- `LAB-M07-01`（CC 版，见 `模块/070-automations-loop-lab.md`）
- `LAB-M07-01-codex`（Codex 版，见 `模块/070-automations-loop-lab-codex.md`）

---

## 本模块依据来源
- SRC-0201 — Run prompts on a schedule（/loop, CC）https://code.claude.com/docs/en/scheduled-tasks.md
- SRC-0202 — Keep Claude working toward a goal（/goal, CC）https://code.claude.com/docs/en/goal.md
- SRC-0203 — Automate work with routines（CC）https://code.claude.com/docs/en/routines.md
- SRC-0101 — Automations（Codex app）https://developers.openai.com/codex/app/automations
- 其余按需：SRC-0204 — Desktop scheduled tasks（CC）https://code.claude.com/docs/en/desktop-scheduled-tasks.md · SRC-0107 — Slash commands（Codex CLI，含 `/goal`）https://developers.openai.com/codex/cli/slash-commands · SRC-0102 — Workflows（Codex）https://developers.openai.com/codex/workflows
