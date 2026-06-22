---
id: SB-02
title: 边栏 · agent harness（agent 的运行环境/挽具）
type: sidebar
status: done
updated: 2026-06-17
source_refs: [SRC-0002]
---

# SB-02 · 边栏：agent harness —— loop 的「下一层」

> **一句话定位**：把镜头从"单条 loop"往里推一格，推到**单个 agent 内部**。模型之外那一整套支撑系统，就是 harness。本边栏是 M01 楼层图最下格 🧰 的展开，任何模块需要解释"模型之外的工程在做什么"时引用 `SB-02` 即可。（SRC-0002）

## 核心观点（中文转述 + 关键短引用）

1. **核心等式：Agent = Model + Harness。** harness = 提示词、工具、基础设施、编排逻辑、hooks、可观测性——**一切不是模型本身的代码与配置**。（SRC-0002）

2. **杠杆在 harness，不在挑模型。** 「一个普通模型配上好 harness，会打败一个好模型配上烂 harness」（"A decent model with a great harness beats a great model with a bad harness"）。同一个模型在不同 harness 下表现差距巨大——这就是为什么本项目练的是"设计 loop/harness"，而不是"换更强的模型"。（SRC-0002）

3. **失败是"技能问题"，不是"模型不行"。** 别等更好的模型，而是把**每一次失败编码成一条永久规则**——agent 出错就在 `AGENTS.md` / `CLAUDE.md` 加约束，或用 hook 拦死。作者叫它 **ratchet（棘轮）原则**：失败只进不退，变成永久信号。（SRC-0002）

4. **设计法则：从想要的行为反推 harness。** 「想要的行为 → 设计 harness 帮模型达成它」（"behaviour we want → harness design to help the model achieve this"）。关键部件：**文件系统 + Git**（持久化状态）、**bash / 代码执行**（通用工具）、**沙箱**（安全隔离）、**hooks**（强制约束，成功沉默、失败详细）、**计划/生成/评估三段分离**（支撑长程自主）。（SRC-0002）

5. **context 是稀缺资源。** 靠压缩、工具输出卸载、技能渐进式暴露来对抗 context rot；Anthropic 发现仅压缩还不够，长任务需要完整上下文重置。（SRC-0002）

6. **harness 不会消亡，只会演变。** 「harness 里的每个部件，都编码了一条'模型目前还做不到什么'的假设」（"every component in a harness encodes an assumption about what the model can't do"）。模型变强，旧部件被移除，但新天花板需要新支撑——形成模型↔harness 的训练闭环。（SRC-0002）

## 和本体系的关联（谁该引用 SB-02）

- **你学的每个原语，都是 harness 的一个零件**：
  - **M02 记忆/状态** = 部件里的"文件系统 + Git 持久化状态"；
  - **M03 skills** = "技能渐进式暴露"；
  - **M08 hooks** = "强制约束（成功沉默、失败详细）"；
  - **M04 sub-agents** = "计划/生成/评估分离"。
- **M01**：本边栏是 M01 楼层图最下格的内容支撑（loop 之下、模型之上的那一层）。
- 与 **SB-01（工厂模型）** 互为上下镜头：SB-01 往上看（多 agent 编排），SB-02 往里看（单 agent 环境）。

## 原文出处
- SRC-0002 — Agent harness engineering（Addy Osmani）：https://addyosmani.com/blog/agent-harness-engineering/
