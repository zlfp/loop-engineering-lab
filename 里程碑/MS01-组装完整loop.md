---
id: MS01
title: 🏁 里程碑 · 组装完整 loop
type: milestone
status: doing
updated: 2026-06-16
source_refs: []
---

# MS01 · 🏁 里程碑：把 M02–M09 的原语组装成一个完整 loop

## 一句话定位

**前面九个模块你逐个学了 loop 的零件；这个里程碑不教新原语，而是让你亲手把它们焊成一台真能转的机器——一个本地零依赖、无人值守也跑得动的「backlog 修复 loop」。** 学会拆零件不等于会装机器：装的时候才会发现"判停忘了接、状态没落盘、护栏没拧"这些只在组装时暴露的缝。MS01 就是来逼出这些缝的。

> 这是**里程碑、不是标准学习模块**：无新源、无金字塔讲解，主体是**两个大型自包含实战 lab**（CC 版 + Codex 版）。本文件只做三件事：① 给你一张「loop 一圈 ↔ 哪个模块的原语」串联地图；② 指向两个实战 lab；③ 给整条 loop 的出师标准。**真正的功夫在两个 lab 里，动手为主。**

---

## 一、你要亲手搭的那个 loop（先看全貌）

一个小项目里躺着 3 个有 bug 的脚本和一个总测试。你要搭一个 loop，让它**自己**：读 backlog → 修一个 → 独立 checker 审一遍 → 把进度写回磁盘 → 判断"全绿了没"，没绿就自动再来一轮，全绿才停——而且这一整圈能用一条 headless 命令在没人盯屏时跑完。

```mermaid
flowchart TB
    A["①心跳：开始这一轮<br/>M07 /loop·routines"] --> B["②读状态：backlog 还剩啥<br/>M02 CLAUDE.md + loop-state.md"]
    B --> C["③派 maker 修一个<br/>M04 sub-agent（M05 worktree 隔离）"]
    C --> D["④checker 独立审，要证据<br/>M04 maker/checker"]
    D --> E["⑤落盘：这轮结果写回状态<br/>M02 状态文件是脊柱"]
    E --> F{"⑥判停：run-tests 全绿 &<br/>backlog 清空？<br/>M07 /goal · M08 Stop hook"}
    F -->|否，自动续轮| A
    F -->|是| G["✅ 停"]
    H["🛡 硬约束/观测：每步必然执行的护栏<br/>M08 hooks（拦改/观测/注入）"] -.贯穿.-> C
    H -.贯穿.-> D
    I["🚀 无人化投放：整圈跑在 headless/CI 上<br/>M09 claude -p / codex exec + 三道安全带"] -.承载整圈.-> A
```

**关键认知**：这张图就是 M01 那张「5 原语 + 记忆 + loop 控制」框架的**落地版**。M01 让你看懂形状，MS01 让你把形状焊成实物。

---

## 二、loop 一圈 ↔ 模块原语 串联地图（本里程碑的核心）

| loop 的一环 | 解决什么 | 来自模块 | Claude Code 落点 | Codex 落点 | 本 lab |
|---|---|---|---|---|---|
| **②记忆/状态** | 记住做到哪、backlog 剩啥（loop 的脊柱） | **M02** | `CLAUDE.md` + `loop-state.md`（状态文件） | `AGENTS.md` + `loop-state.md` | **必做** |
| **③分派 + 隔离** | 派人去修、并行不踩文件 | **M04**+M05 | `.claude/agents/*.md`（+ `isolation: worktree`） | `.codex/agents/*.toml`（+ worktree） | 必做 M04；M05 认知 |
| **④执行（maker）** | 真正动手改 | **M04** | 主 agent / maker 角色 | 内置 `worker` / 主线 | **必做** |
| **⑤检查（checker）** | 写的人和查的人分开，要证据 | **M04** | `.claude/agents/checker.md` | `.codex/agents/checker.toml` | **必做** |
| **⑥判停（何时收手）** | 全绿才停，否则自动续轮 | **M07**+**M08** | `/goal` 或手写 `Stop` hook | 手写 command `Stop` hook（无 `/goal` 续轮） | **必做** |
| **⑧硬约束/观测** | 把"必须发生的事"钉成必然执行 | **M08** | `.claude/settings.json` hooks | `.codex/hooks.json`（只 command） | **必做** |
| **①心跳（何时开始）** | 给 loop 定时/续轮的触发 | **M07** | `/loop`、routines、Desktop task | Automations（thread/分钟级） | 可选 |
| **⑨真正动手（对外）** | 开 PR、更新 ticket | **M06** | MCP server / connector | Apps / MCP | 认知 |
| **⑩无人化投放** | 整圈离开人、跑到 CI | **M09** | `claude -p` + 三道安全带 | `codex exec` + 沙箱 | **必做** |
| **贯穿·固化知识** | 别每轮重讲项目知识 | **M03** | `SKILL.md` | `SKILL.md` | 认知 |

> **为什么有的"必做"有的"认知"**：本 lab 主线是**本地、零依赖、串行**的 backlog 修复——它**不需要**真实 connector（M06）开 PR，也**不强需要** worktree（M05）并行隔离。这两个原语你已在各自模块的 lab 里单独练过；这里把它们标"认知"，是让你看清**它们在完整 loop 里挂在哪一环**，而不是再跑一遍。聚焦能让你把"判停 + 落盘 + 护栏 + 无人化"这四个**最容易在组装时出错**的环节焊牢。

---

## 三、两个实战 lab（动手主体）

| lab | 文件 | 练的是 |
|---|---|---|
| **CC 版** `LAB-MS01-01` | `里程碑/MS01-组装完整loop-lab.md` | 用 `CLAUDE.md`+状态文件 / `.claude/agents` / `/goal`·Stop hook / `claude -p`+三道安全带 把 loop 串成一圈 |
| **Codex 版** `LAB-MS01-01-codex` | `里程碑/MS01-组装完整loop-lab-codex.md` | 同一个 loop，用 `AGENTS.md` / `.codex/agents` TOML / 手写 command Stop hook / `codex exec`+沙箱 串起来 |

**为什么出两个**：核心论点贯穿全项目——**环路的骨架（触发→执行→判停→反馈）与工具无关，但承载它的模态可以不对称**。同一个 backlog loop，CC 用 `/goal` 一键就有"判停续轮"，Codex 没有这个封装、得用 command Stop hook 手搓——把同一台机器在两套工具上各装一遍，你才真正拥有"形状思维"，而不是只会背某一个工具的命令。两个 lab 都**自包含**，挑你常用的那个工具做即可；两个都做能最直接地体会这层不对称。

---

## 四、整条 loop 的出师标准（能力，不是"读完了"）

- [ ] 你能对着上面的串联地图，**不看文档**讲清这个 loop 的每一环用了哪个原语、为什么需要它。
- [ ] 你**亲手让一个 loop 无人值守地**把 backlog 里 3 个 bug 全修绿（`run-tests.sh` 打印 `ALL PASS`），全程没手动点过"允许"。
- [ ] 你的 loop 里：**状态落了盘**（新窗口零上下文能接管）、**判停是独立判定**（不是干活的模型自己说"我觉得行了"）、**关键护栏是 hook**（不是指望模型每轮自觉）、**无人化拧了三道安全带**（轮次/权限/可复现）。
- [ ] 完成 `LAB-MS01-01`（CC）**或** `LAB-MS01-01-codex`（Codex）至少一个的全部必做任务。
- [ ] 你能说出这个 loop **最可能在哪一环崩**，以及你用什么把它兜住（对应下面"组装常见误区"）。

---

## 五、组装常见误区（只在"装机器"时才暴露的坑）

- **把判停写成模型自评**：让干活的模型自己说"修好了"就停 = 没有 checker 的自我盖章。判停要么用 `/goal`（独立小模型每轮判，且**只认 agent surface 到对话里的证据**），要么用 Stop hook **真跑 `run-tests.sh` 看退出码**。（M04 + M07 + M08）
- **状态不落盘**：进度只在对话里 = 一次 compaction 或换窗口就忘了 backlog 修到哪。状态文件是脊柱，每轮必须写回磁盘。（M02）
- **护栏靠"写进 prompt 盼它照做"**：无人值守时"别改测试文件"这种铁律必须是 **hook 硬约束**（PreToolUse exit 2 拦下），否则 agent 可能改测试来"作弊修绿"。（M08）
- **无人化不拧安全带**：`claude -p` / `codex exec` 一旦没人盯，**轮次上限 / 权限 / 可复现**从"可选"变"唯一防线"——不拧就是放任它无限烧或乱写。（M09）
- **"有返回 = 成功"**：headless 撞轮次上限也会返回。CC 看 `ResultMessage.subtype`，Codex 读 JSONL/自验 `run-tests.sh` 退出码——**别只看有没有输出**。（M09）
- **认知投降**：loop 跑顺了就不读它改了什么 = 理解债越涨越快。loop 改变工作、不替你验证。（M01/M10 伏笔）

---

## 六、关联文件
- 实战 lab（CC）：`里程碑/MS01-组装完整loop-lab.md`（`LAB-MS01-01`）
- 实战 lab（Codex）：`里程碑/MS01-组装完整loop-lab-codex.md`（`LAB-MS01-01-codex`）
- 上游原语：M02 记忆 / M04 sub-agents / M07 调度·判停 / M08 hooks / M09 无人化（见 `模块/`）
- 下一站：M10「工程素养与风险」——loop 装好之后，怎么不被它反噬（理解债 / 认知投降 / 验证仍在你身上）。
