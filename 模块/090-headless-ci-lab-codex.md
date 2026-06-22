---
id: LAB-M09-01-codex
module: M09
tool: codex
type: lab
status: todo
updated: 2026-06-16
source_refs: [SRC-0105, SRC-0104, SRC-0106]
required_env: [已安装并登录的 Codex；本机有 jq（brew install jq）与 git；主线会真实调用你已登录的 Codex（消耗额度）但无需额外 API key；可选任务 T11 需 OPENAI_API_KEY/CODEX_API_KEY]
---

# LAB-M09-01-codex · 用 `codex exec` 把 loop 无人化跑起来：headless + 以「沙箱」为主的安全带（本地可跑）

> 本 lab 自包含：只读本文件即可完成，**无需回翻任何学习 md**。这是 `LAB-M09-01`（Claude Code 版）的 **Codex 版**，独立可做。
> 主线全程在本机一个小项目里跑 `codex exec`（非交互模式），**会真实调用你已登录的 Codex**，但不需要任何额外 API key。🔒 红线：任何会提交的文件里**绝不**写明文 token/key。

## 目标（Why）
做完你能：(1) 用 **`codex exec`（headless / 非交互模式）**把一次 loop 变成一条可管道、可脚本的命令，理解它是 CI / SDK 的**共同根**；(2) 拧无人化的安全带——尤其看清 **Codex 把「沙箱权限」做成了默认更紧的一等旋钮**（默认 **read-only**），这正对应 CC 的「权限模式」那道安全带；(3) 拿到**机读结果**（`--json` 的 JSONL 事件流、`--output-schema` 结构化、`-o` 写最终消息），并诚实看到 Codex **没有 CC 那个单一 `subtype` 字段**、判成败要读 JSONL 事件 / 自验；(4) 把 loop **嵌进脚本**当项目级 linter；(5) 看清 Codex GitHub Action / Codex SDK 只是同一个 headless loop 的不同投放场，并诚实对比 CC 的差异。

## 真实场景
你想让"跑测试并修好失败"这件事变成 CI 里的一个 step、build 脚本里的一行、或被 webhook 触发的任务。第一步永远是：**先让它在本机非交互地、安全地跑一次**。本 lab 用一个故意写错的小脚本，让你在**没人盯屏**的设定下体会 Codex 的安全带——重点是它**默认 read-only 沙箱**：不显式放权，它连文件都改不了。这是 Codex 相对 CC 最显眼的"无人化默认更安全"的取向。

## 内联上下文（做本练习需要知道的最小知识）

**核心心智：headless = 非交互地起一次 agent loop**
- 交互式 `codex` 默认"你在场、能随时打断"；`codex exec "<prompt>"` 是**非交互模式**：起一次 loop，跑完直接返回，**没人临场纠偏**。
- agent loop 的一轮：收 prompt → 模型评估并响应（文本 和/或 调工具）→ 执行工具 → 结果喂回 → 重复，直到某轮**不再调任何工具**就结束。Codex 用 `--json` 把这些暴露成 **JSONL 事件**（`thread.started` / `turn.started` / `item.completed` / `turn.failed`）。
- **无人化时安全带从"可选"变"唯一防线"**。Codex 的三道：
  - **权限 = 沙箱**（主旋钮）：`--sandbox` 默认 **read-only**，按需 `workspace-write` / `danger-full-access`（仅隔离 CI）。**这是和 CC 最大的取向差异——Codex 默认就不许写。**
  - **轮次/预算上限**：⚠️ 诚实差异——Codex `codex exec` **没有** CC `--max-turns` 那样的一键 flag；要框轮次主要靠**沙箱 + 脚本侧**（如 `timeout`、wrapper）或 SDK 控 thread。
  - **停机条件**：见 M07（Codex 要手搓判停）/ M08（command Stop hook）。

**`codex exec` 关键 flag（背这几个就够开干）**
- `codex exec "<prompt>"`：非交互。**进度走 stderr、最终消息走 stdout**（天然可管道）。
- 管道：`cat x.txt | codex exec "..."`；或 `cat prompt.txt | codex exec -`（stdin 当完整 prompt）。
- `--json`：输出 **JSONL 事件流**（机读）。
- `--output-schema <path>`：让结果符合给定 **JSON Schema**（⚠️ 接的是**文件路径**，不像 CC `--json-schema` 可内联）。
- `-o, --output-last-message <path>`：把**最终消息**写到文件。
- `--sandbox read-only|workspace-write|danger-full-access`：默认 **read-only**。
- `--ephemeral`（不落 session 文件）/ `--ignore-user-config`（跳过 `$CODEX_HOME/config.toml`）/ `--ignore-rules` / `--skip-git-repo-check`：对应 CC `--bare` 的"可复现/隔离"意图。
- 续传：`codex exec resume --last "..."` / `codex exec resume <SESSION_ID>`。
- 认证：用你已登录的 Codex；一次性 inline 可 `CODEX_API_KEY=<key> codex exec ...`（别写进文件）。

**怎么判断 loop 干完没（无人化必会，且与 CC 不同）**
- Codex **没有** CC 那个单一 `subtype` 字段。判成败靠：① `--json` 的 JSONL 里有没有 `turn.failed`；② 用 `-o last.txt` 取最终消息看它怎么说；③ **最可靠：自己跑一遍 `./test.sh` 验证**——别只信模型的自述。

## 前置与检查命令
```bash
codex --version
jq --version        # 没有就 brew install jq
git --version
```
- `codex exec` 若提示未登录：先 `codex login` 一次。
- 不确定某 flag/菜单叫什么时，以你本机 Codex 当前 `codex exec --help` 为准（具体入口随版本演进；本 lab 的 `codex exec` / `--json` / `--output-schema` / `--sandbox` / read-only 默认 / resume 是稳定的）。
- 本 lab 主线**不需要**额外 API key（用你已登录的 Codex）；只有可选 SDK 任务 T11 需要。

## 工作目录
```bash
mkdir -p ~/loop-lab/M09-01-codex && cd ~/loop-lab/M09-01-codex && git init
```

## 任务清单（勾选即断点）

- [ ] **T1 造最小项目骨架**（零依赖，纯 shell：一个有 bug 的脚本 + 测试 + 一个带 typo 的文档）：
  ```bash
  cd ~/loop-lab/M09-01-codex
  cat > add.sh <<'EOF'
  #!/usr/bin/env bash
  # adds two numbers
  echo $(( $1 - $2 ))
  EOF
  chmod +x add.sh
  cat > test.sh <<'EOF'
  #!/usr/bin/env bash
  got=$(./add.sh 2 3)
  if [ "$got" = "5" ]; then echo PASS; exit 0; else echo "FAIL: add 2 3 = $got, want 5"; exit 1; fi
  EOF
  chmod +x test.sh
  ./test.sh                       # 现在应打印 FAIL
  printf 'This sentance has a typo. The qiuck brown fox.\n' > notes.txt
  ```

- [ ] **T2 第一个 headless 调用（默认 read-only，体会非交互）**：
  ```bash
  codex exec "用一句话说明 add.sh 是干什么的、有没有 bug"
  ```
  观察：它**没进交互界面**，进度打到 stderr、最终答案到 stdout 就退出；默认 **read-only** 沙箱，它**只能读不能改**。存 `evidence-headless-basic.txt`。一句话：这跟你平时进 `codex` 聊有什么本质不同？

- [ ] **T3 管道化 · 把 loop 当 typo linter**：
  ```bash
  cat notes.txt | codex exec "you are a typo linter. 列出每个拼写错误, 格式 'word -> correction', 别的都不要输出。" > typos.txt
  cat typos.txt
  ```
  观察：loop 像普通命令行工具一样吃 stdin、吐 stdout、可重定向。存 `evidence-pipe.txt`。

- [ ] **T4 结构化 / 机读输出（`--json` + `--output-schema` + `-o`）**：
  ```bash
  # (a) JSONL 事件流: 看 loop 的内部事件
  codex exec --json "notes.txt 里有几个拼写错误? 只回一个数字。" | jq -c 'select(.type? // .)' | head -20
  # (b) output-schema (注意是文件路径) + 把最终消息写到文件
  cat > schema.json <<'EOF'
  {"type":"object","properties":{"typos":{"type":"array","items":{"type":"string"}}},"required":["typos"]}
  EOF
  cat notes.txt | codex exec "extract the misspelled words" --output-schema ./schema.json -o ./last.json
  cat ./last.json
  ```
  观察：`--output-schema` 把结果约束成你给的 JSON 形状；`-o` 把最终消息落盘，方便下游脚本读。存 `evidence-structured.txt`，写一句：为什么无人化 / CI 里要结构化输出而不是自由文本？

- [ ] **T5 安全带 · 沙箱（重头戏，Codex 的主旋钮）**：先用**默认 read-only** 让它修 bug——它**改不动**：
  ```bash
  codex exec "运行 ./test.sh, 找出并修复 add.sh 里的 bug, 直到 ./test.sh 打印 PASS。"
  ./test.sh        # 大概率仍 FAIL —— 因为默认 read-only, 它无权写文件
  ```
  观察：默认沙箱下它**没法改 add.sh**（顶多告诉你哪错了）。这就是 Codex"无人化默认更安全"的取向。把现象存 `evidence-sandbox-readonly.txt`。
  - 一句话：这和 CC 默认会尝试编辑（要你用 `--permission-mode`/`--allowedTools` 去管）相比，谁的默认更紧？

- [ ] **T6 放开沙箱, 让它无人化真修好（`--sandbox workspace-write`）**：
  ```bash
  codex exec --sandbox workspace-write "运行 ./test.sh, 找出并修复 add.sh 里的 bug, 改完再跑一次确认 ./test.sh 打印 PASS。"
  ./test.sh        # 现在应打印 PASS
  cat add.sh       # 应已把 - 改成 +
  ```
  观察：给了 `workspace-write` 它才能改文件，全程没人点过"允许"。把过程 + 最终 PASS 存 `evidence-autofix.txt`。
  - 一句话：CI 里为什么沙箱"就低不就高"（能 `workspace-write` 就不给 `danger-full-access`）？

- [ ] **T7 轮次上限的诚实差异 + 判成败要自验**：
  ```bash
  # Codex exec 没有 CC 的 --max-turns 一键 flag。要框时间/轮次, 常用 shell 的 timeout 兜底:
  timeout 60 codex exec --sandbox workspace-write "运行 ./test.sh; 若失败就修 add.sh 再跑, 直到 PASS。" ; echo "exit=$?"
  ./test.sh        # 用真实退出码自验, 别只信模型自述
  ```
  观察 + 回答（存 `evidence-stopping.txt`）：① Codex 这里没有 `--max-turns`，你用什么兜住"别无限烧"？② 为什么"模型说修好了" ≠ "真修好了"，你最终靠什么判（提示：`./test.sh` 的退出码）？③ 这和 CC 用 `--output-format json` 读 `subtype` 判成败相比，差在哪？

- [ ] **T8 可复现（`--ephemeral` / `--ignore-user-config`）**：
  ```bash
  printf '# 项目约定\n本项目所有 shell 脚本必须以 #!/usr/bin/env bash 开头。\n' > AGENTS.md
  echo "--- 普通模式(会读项目/用户配置) ---"
  codex exec "本项目 AGENTS.md 里写了什么约定? 一句话。"
  echo "--- 忽略用户配置 + 不落 session ---"
  codex exec --ignore-user-config --ephemeral "本项目 AGENTS.md 里写了什么约定? 一句话。"
  ```
  观察：`--ignore-user-config` 跳过 `$CODEX_HOME/config.toml`、`--ephemeral` 不落 session 文件——这对应 CC `--bare` 的"换台机器结果一样"。存 `evidence-reproducible.txt`，写一句：CI 里为什么要这种"可复现"姿势？

- [ ] **T9 会话续传（`codex exec resume`）**：
  ```bash
  codex exec "记住这个数字: 4242。回一个 ok。"
  codex exec resume --last "我刚让你记的数字是多少?"      # 应答 4242
  ```
  观察：`resume --last` 接回上一次上下文（也可 `codex exec resume <SESSION_ID>`）。存 `evidence-resume.txt`。

- [ ] **T10（可选 · Codex GitHub Action 认知，不强制真跑）**：把同一个 headless loop 投到 CI。**真跑需要**：一个 GitHub 仓库 + 把 `OPENAI_API_KEY` 存进 GitHub Secrets。这里只**写出并读懂** workflow：
  ```bash
  mkdir -p .github/workflows .github/codex/prompts
  printf 'Review the changes in this PR for bugs and typos. Be concise.\n' > .github/codex/prompts/review.md
  cat > .github/workflows/codex.yml <<'EOF'
  name: Codex review
  on:
    pull_request:
      types: [opened, synchronize, reopened]
  jobs:
    codex:
      runs-on: ubuntu-latest
      permissions:
        contents: read
      steps:
        - uses: actions/checkout@v5          # 必须先 checkout, 否则 Codex 读不到仓库
        - name: Run Codex
          uses: openai/codex-action@v1
          with:
            openai-api-key: ${{ secrets.OPENAI_API_KEY }}
            prompt-file: .github/codex/prompts/review.md
            # sandbox / safety-strategy 在这里拧权限安全带
  EOF
  ```
  回答（存 `evidence-gha.txt`）：① `${{ secrets.OPENAI_API_KEY }}` 为什么不能写明文？② 为什么必须先 `actions/checkout@v5`？③ Codex Action 用 `sandbox` 控权限——对应本 lab 哪个练习？

- [ ] **T11（可选 · Codex SDK，需 `OPENAI_API_KEY`）**：体会"用库自建 loop"。`codex exec` 是 CLI 形状，Codex SDK 让你在自己的进程里调同一套 loop：
  ```bash
  echo "${OPENAI_API_KEY:+set}"      # 应打印 set; 没有就跳过本任务
  npm init -y >/dev/null 2>&1 && npm i @openai/codex-sdk >/dev/null 2>&1
  cat > agent.mjs <<'EOF'
  import { Codex } from "@openai/codex-sdk";
  const codex = new Codex();
  const thread = codex.startThread();
  const result = await thread.run("What files are in this directory?");
  console.log(result.finalResponse ?? result);
  EOF
  node agent.mjs
  ```
  对比：SDK 用 `new Codex()` → `startThread()` → `thread.run()`，比 `codex exec` 更适合嵌进应用做程序化状态管理。一句话存 `evidence-sdk.txt`：什么情况下你会从 `codex exec` 升级到 Codex SDK？

- [ ] **T12（可选 · CC 跨工具体感）**：同一套无人化在 Claude Code 是 `claude -p "<prompt>"`；结构化用**可内联**的 `--json-schema`（Codex 是文件路径 `--output-schema`）；权限主旋钮是 **`--permission-mode` + `--allowedTools`**（Codex 是 **`--sandbox` 级别**，且默认更紧）；轮次有**一键 `--max-turns`**（Codex 无，要 `timeout`/wrapper 兜）；判成败有**单一 `subtype`**（Codex 读 JSONL/自验）；可复现用 `--bare`。用一句话记下这五个差异点。

## 验收 · 出师标准（可自检）
- [ ] `evidence-headless-basic.txt`：`codex exec` 非交互跑了一次并返回，能说清它和交互式会话、以及"默认 read-only"的含义。
- [ ] `evidence-pipe.txt`：用管道把 loop 当 typo linter（吃 stdin、吐 stdout）。
- [ ] `evidence-structured.txt`：用 `--output-schema`（文件路径）+ `-o` 拿到结构化结果，能说清无人化为何要结构化。
- [ ] `evidence-sandbox-readonly.txt`：默认 read-only 下 loop **改不动文件**，能说清这是 Codex"默认更紧"的取向。
- [ ] `evidence-autofix.txt`：`--sandbox workspace-write` 后 loop **全程无人值守把 test.sh 修绿**。
- [ ] `evidence-stopping.txt`：能说清 Codex **没有 `--max-turns`**（用 `timeout`/wrapper 兜）、且判成败要**自验 `./test.sh` 退出码**，并对比 CC 的 `subtype`。
- [ ] `evidence-reproducible.txt`：用 `--ignore-user-config` / `--ephemeral` 求可复现，能说清 CI 为何要它。
- [ ] `evidence-resume.txt`：`codex exec resume --last` 接回上一次上下文。
- [ ] 你能口头说清：headless 是 CI/SDK 的共同根、Codex 的安全带（沙箱为主 / 轮次靠兜 / 自验判成败）、以及与 CC 的几个实质差异。
> 全部打勾（T10–T12 可选）= 通过 LAB-M09-01-codex。回 `进度.md` 的「Codex 伴随 lab 进度」标记完成（按 `START-HERE.md` 写回顺序）。

## 踩坑回填（遇到就记：现象 / 原因 / 解决）
-（留空）

## 主动回忆关卡（合上本文件答）
1. Codex 无人化的"权限安全带"是什么？默认是哪一档？要让它能改文件得给哪一档？这和 CC 的取向差在哪？
2. Codex `codex exec` 没有 CC 的 `--max-turns`，你怎么兜住"别无限烧"？判 loop 到底成没成功，你最终靠什么（而不是模型自述）？
3. `--ephemeral` / `--ignore-user-config` 解决什么问题？对应 CC 的哪个 flag？

## 延伸阅读（非完成本 lab 所必需）
- SRC-0105 Non-interactive mode · codex exec（Codex）https://developers.openai.com/codex/noninteractive
- SRC-0104 GitHub Action（Codex）https://developers.openai.com/codex/github-action
- SRC-0106 Codex SDK（Codex）https://developers.openai.com/codex/sdk
- 配套学习 md：`模块/090-headless-ci.md`（M09，含 CC↔Codex 双工具对照）
