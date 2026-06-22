---
id: SB-03
title: 边栏 · CC Common workflows（操作 recipe 指针）
type: sidebar
status: done
updated: 2026-06-17
source_refs: [SRC-0252]
---

# SB-03 · 边栏：CC Common workflows —— 操作 recipe 指针

> **一句话定位**：这是 Claude Code 官方「Common workflows」页——日常开发套路的 **recipe 合集**，**操作手册性质，不是框架视角**。它大部分内容已被本体系各模块覆盖，所以本边栏**只作指针**（不展开转述），单独收录那些本体系没单列的操作小招。需要"查 CC 现成工作流话术/快捷操作"时引用 `SB-03`。（SRC-0252）

## 已被本体系覆盖的部分（去对应模块看，不在这里重复）

- 并行 worktree（`claude --worktree <name>`）→ **M05**
- 委派 sub-agent 做调研 → **M04**
- 定时跑（routines / Desktop task / GitHub Actions / `/loop`）→ **M07**
- 管道进脚本做无人化/CI（`… | claude -p "…"`）→ **M09**
- plan mode 先看再改 → 见各模块的权限/计划讨论

## 本边栏单独收录：本体系没单列的操作小招（按需查）

- **`@` 引用**：`@src/utils/auth.js` 直接把文件内容塞进对话；`@src/components` 给目录清单；`@server:resource`（如 `@github:repos/owner/repo/issues`）拉 MCP 资源。
- **给 Claude 看图**：拖拽图片进窗口 / `ctrl+v` 粘贴截图（注意不是 `cmd+v`）/ 直接给图片路径——用于贴报错截图、UI 稿、架构图。
- **续会话（跨多次坐下接着干）**：`claude --continue`（接最近一次）/ `claude --resume`（列表选）/ 会话内 `/resume` / `claude --from-pr <number>`（从某 PR 关联会话恢复）。
- **plan mode 命令式入口**：`claude --permission-mode plan`，或会话中 `Shift+Tab` 切换——读文件、出计划、不落盘，批准后才改。
- **prompt recipes**：探索陌生代码库 / 修 bug / 重构 / 写测试 / 开 PR / 写文档的话术模板（"give me an overview of this codebase"、"trace the login process from front-end to database" 之类），可直接抄改。

## 原文出处
- SRC-0252 — Common workflows（Claude Code 官方文档）：https://code.claude.com/docs/en/common-workflows.md
