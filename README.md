# Loop Engineering 学习与实践

一套用 Markdown 持久化的「Loop Engineering 实践」学习 + 练习体系。目标：从「会读文档」跨到「会搭真实 loop」。

## 面向谁

- 熟练开发者
- 用过 Claude Code 或 Codex 的基础功能
- 想系统学习如何用 AI 编程工具搭建自动化 loop

## 怎么开始

1. 用 [Obsidian](https://obsidian.md/) 或任意 Markdown 编辑器打开本目录
2. 阅读 [`START-HERE.md`](START-HERE.md) 了解协议和结构
3. 从 `模块/010-总览与心智模型.md` 开始学习，配合对应的 lab 文件动手练

## 内容结构

```
├── 模块/          10 个核心模块（学习 md + CC lab + Codex lab）
├── 里程碑/        2 个里程碑（MS01 组装完整 loop、MS02 毕业）
├── 边栏/          3 个参考边栏
├── 源/            70 条源材料索引
├── START-HERE.md  续传协议（AI 入口）
├── CLAUDE.md      Claude Code 入口
├── AGENTS.md      Codex 入口
└── 进度.md        进度跟踪
```

### 模块列表

| 编号 | 主题 |
|------|------|
| M01 | 总览与心智模型 |
| M02 | 记忆与状态（loop 的脊柱） |
| M03 | Skills（固化项目知识） |
| M04 | Sub-agents（maker/checker） |
| M05 | Worktrees（并行隔离） |
| M06 | Plugins & Connectors（MCP） |
| M07 | Automations / 调度 / Loop 控制 |
| M08 | Hooks（生命周期注入） |
| M09 | 无人化 / CI / 程序化 |
| M10 | 工程素养与风险 |

## 配合 AI 使用

本项目设计为可以在 Claude Code 或 Codex 中直接打开使用。AI 读取 `CLAUDE.md` 或 `AGENTS.md` 作为入口，自动了解项目结构和协议，辅助你学习和做 lab。

## 声明

- 本项目是个人学习笔记，内容基于 [Anthropic Claude Code](https://code.claude.com/) 和 [OpenAI Codex](https://developers.openai.com/) 官方文档的理解与转述
- 本项目由 AI 协助制作（详见 `进度.md` 会话日志），人工审核和决策
- 如有错误或过时内容，欢迎提 issue 或 PR

## License

[CC BY-SA 4.0](LICENSE) — 自由分享和改编，需署名并以相同方式共享。
