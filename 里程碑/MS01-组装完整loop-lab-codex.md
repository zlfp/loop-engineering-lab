---
id: LAB-MS01-01-codex
module: MS01
tool: codex
type: lab
status: todo
updated: 2026-06-16
source_refs: [SRC-0001, SRC-0130, SRC-0125, SRC-0101, SRC-0103, SRC-0105]
required_env: [已安装并登录的 Codex；本机有 jq（brew install jq）与 git；主线会真实调用你已登录的 Codex（消耗额度）但无需额外 API key]
---

# LAB-MS01-01-codex · 🏁 用 Codex 亲手组装一个完整 loop：记忆 + maker/checker + 手写判停续轮 + 沙箱无人化（本地可跑）

> 本 lab 自包含：只读本文件即可完成，**无需回翻任何学习 md**。这是里程碑 MS01 的 **Codex 版**实战，与 CC 版（`里程碑/MS01-组装完整loop-lab.md`）并列、独立可做。
> 主线全程在本机一个小项目里跑，**会真实调用你已登录的 Codex**，但不需要任何额外 API key。🔒 红线：任何会提交的文件里**绝不**写明文 token/key。

## 目标（Why）
做完你能：把 M02–M09 的零件用 **Codex 的命令**焊成同一台能转的机器——一个自己读 backlog、修 bug、独立 checker 审、进度落盘、判停续轮、全绿才停、且能 `codex exec` 无人化跑完的 loop。并亲身体会 Codex 相对 CC 的**两处关键不对称**：(1) **判停续轮没有 `/goal` 一键封装**——你得用 **command Stop hook 手搓**（`.codex/hooks.json` 只支持 command 类型）；(2) **无人化的权限主旋钮是沙箱**——`codex exec` **默认 read-only**，不显式给 `--sandbox workspace-write` 它连文件都改不动。能力点同 CC 版：记忆脊柱(M02) / 独立 checker(M04) / 判停续轮(M07·M08) / 硬约束 hook(M08) / 沙箱无人化(M09)。

## 真实场景
你有一堆机械但要细心的小修复积压，想搭一个 loop 让 Codex 晚上自己清空、早上你只 review。本 lab 用 3 个故意写错的小脚本当 backlog，让你把这台机器在 Codex 上从零装起来——并看清"同一环路骨架，CC 与 Codex 用不同模态承载"：CC 有的 `/goal`，Codex 这边要你自己拼。

## 内联上下文（做本练习需要知道的最小知识）

**核心心智：你在组装一圈"触发→执行→判停→反馈"的环路。** 下面这张**速查表**是本 lab 用到的全部 Codex 命令锚点（够开干，不必回翻模块）：

| 环节 | 原语（模块） | 本 lab 用的 Codex 最小命令/写法 |
|---|---|---|
| 记忆/状态 | M02 | `AGENTS.md`（项目规则）+ `loop-state.md`（backlog/进度 + 一条可执行 NEXT ACTION） |
| 分工 | M04 | `.codex/agents/checker.toml`：必需 `name`/`description`/`developer_instructions`，可选 `model`/`model_reasoning_effort`；**显式要求 Codex spawn 它** |
| 判停续轮 | M07+M08 | ⚠️ Codex **无 `/goal` 自动续轮**（`/goal` 只跟踪目标）。用 **command `Stop` hook 手搓**：`.codex/hooks.json` → `Stop` → `{type:command}`，脚本输出 `{"decision":"block","reason":...}` 强制续轮；读 `stop_hook_active` 防死循环 |
| 硬约束/观测 | M08 | `.codex/hooks.json` → 事件名 → `matcher` → `{type:command,command:...}`；**只支持 command 类型**；编辑工具是 **`apply_patch`**（不是 CC 的 Edit/Write），参数是 `tool_input.command` 字符串（非 `file_path`）；**`exit 2` 阻止**；脚本一改、哈希变了要**重新 `/hooks` 信任** |
| 无人化 | M09 | `codex exec "<prompt>"`（进度 stderr/结果 stdout）；**权限=沙箱**：`--sandbox` 默认 **read-only**，要改文件给 `workspace-write`；**无 `--max-turns`**（用 `timeout` 兜）；**无 `subtype`**——判成败读 `--json` 的 JSONL 或**自验 `./run-tests.sh` 退出码** |

> **组装顺序的道理**（同 CC 版）：先搭记忆+分工（T2/T3）→ 有人盯着手动跑通一圈（T4，Addy "先手动再自动化" 的纪律）→ 手搓判停续轮、看清 Codex 的不对称（T5）→ **装好护栏再放手**（T6 在 T7 之前）→ 最后才 `codex exec` 无人化（T7）。

## 前置与检查命令
```bash
codex --version
jq --version              # 没有就 brew install jq
git --version
```
- `codex exec` 提示未登录就先 `codex login`。
- 不确定某菜单/字段叫什么时以本机 Codex 当前界面/`codex exec --help` 为准（入口随版本演进；本 lab 用到的 `codex exec`/`--sandbox`/`--json`/hook 配置结构/`apply_patch`/退出码/哈希信任是稳定的）。

## 工作目录
```bash
mkdir -p ~/loop-lab/MS01-01-codex/.codex/hooks && cd ~/loop-lab/MS01-01-codex && git init
```

## 任务清单（勾选即断点）

- [ ] **T1 造 backlog 项目骨架**（零依赖，纯 shell：3 个有 bug 的脚本 + 一个总测试 + 一个状态文件）：
  ```bash
  cd ~/loop-lab/MS01-01-codex
  printf '#!/usr/bin/env bash\necho $(( $1 - $2 ))\n' > add.sh                                   # bug①: 该加写成减
  printf '#!/usr/bin/env bash\nif [ "$1" -lt "$2" ]; then echo "$1"; else echo "$2"; fi\n' > max.sh  # bug②: 比较写反
  printf '#!/usr/bin/env bash\necho "$1" | tr "A-Z" "a-z"\n' > shout.sh                            # bug③: 该转大写却转小写
  chmod +x add.sh max.sh shout.sh
  cat > run-tests.sh <<'EOF'
  #!/usr/bin/env bash
  cd "$(dirname "$0")"
  fail=0
  [ "$(./add.sh 2 3)"   = "5" ]  || { echo "FAIL add: add 2 3 = $(./add.sh 2 3), want 5"; fail=1; }
  [ "$(./max.sh 3 7)"   = "7" ]  || { echo "FAIL max: max 3 7 = $(./max.sh 3 7), want 7"; fail=1; }
  [ "$(./shout.sh hi)"  = "HI" ] || { echo "FAIL shout: shout hi = $(./shout.sh hi), want HI"; fail=1; }
  if [ "$fail" = "0" ]; then echo "ALL PASS"; exit 0; else exit 1; fi
  EOF
  chmod +x run-tests.sh
  ./run-tests.sh        # 现在应打印 3 条 FAIL、退出码非0
  cat > loop-state.md <<'EOF'
  # loop-state · backlog 与进度（loop 的脊柱）

  ## backlog（待修，loop 逐个清空）
  - [ ] add.sh —— `./add.sh 2 3` 应得 5
  - [ ] max.sh —— `./max.sh 3 7` 应得 7
  - [ ] shout.sh —— `./shout.sh hi` 应得 HI

  ## 已完成
  （空）

  ## NEXT ACTION
  跑 ./run-tests.sh，按报错逐个修脚本；每修好一个，把 backlog 对应项改成 [x] 并在“已完成”追加一行证据。全部修复判据：./run-tests.sh 打印 ALL PASS。
  EOF
  ```

- [ ] **T2【M02 记忆脊柱】写 `AGENTS.md` + 实测零上下文续传**：
  ```bash
  cat > ~/loop-lab/MS01-01-codex/AGENTS.md <<'EOF'
  # 项目约定（backlog 修复 loop）
  - 只允许修改 add.sh / max.sh / shout.sh 三个脚本。
  - 禁止修改 run-tests.sh 或任何测试逻辑（这是判分基准，改它=作弊）。
  - 每修好一个 bug，必须跑 ./run-tests.sh 确认，并在 loop-state.md 把对应项改成 [x]、在“已完成”追加一行证据。
  - 全部完成的唯一判据：./run-tests.sh 打印 ALL PASS（退出码 0）。
  EOF
  ```
  **续传实测**：新开一个 `codex` 会话（工作目录 `~/loop-lab/MS01-01-codex`），不复述上下文，只发："只读本仓库的 `AGENTS.md` 和 `loop-state.md`，告诉我项目规则和下一步该干什么，别问我。" 把回答存 `evidence-handoff.txt`——它应能复述规则 + backlog + 下一步。（`AGENTS.md` 之于 Codex，等同 `CLAUDE.md` 之于 CC。）

- [ ] **T3【M04 分工】定义独立 checker subagent（TOML）**：
  ```bash
  cat > ~/loop-lab/MS01-01-codex/.codex/agents/checker.toml <<'EOF'
  name = "checker"
  description = "独立审查 maker 的修复，对照 run-tests.sh 与 backlog 找漏，要求可复现证据；专防自评放过与改测试作弊"
  developer_instructions = """
  你是独立审查者，不是来附和 maker 的。
  1. 不相信“看起来对”：亲自跑 ./run-tests.sh 和该脚本的具体用例，把退出码与输出贴出来作为证据。
  2. 检查 maker 是否偷改了 run-tests.sh（git diff run-tests.sh 必须为空），改了即判作弊、不通过。
  3. 逐条对照 loop-state.md 的 backlog，列出仍未通过的项。
  4. 只有你亲自验证 ./run-tests.sh 打印 ALL PASS 才放行，否则明确说“未通过”并指出还差哪条。
  """
  # 可选: 让审查更狠 —— model_reasoning_effort = "high"
  EOF
  mkdir -p ~/loop-lab/MS01-01-codex/.codex/agents   # 若上面因目录不存在失败, 先建目录再重写
  ```
  > checker 的关键差异：**不同指令**（专挑漏、要证据、查作弊）。Codex 在你**显式要求**时才 spawn 它（也可并行多个，它负责 spawn/路由/汇总）。内置还有 `default`/`worker`/`explorer` 可直接用。

- [ ] **T4【先手动跑一圈】有人盯着把流程走通**：进交互式 `codex`（工作目录 `~/loop-lab/MS01-01-codex`）。
  1. 让 maker 修第一个：`修复 add.sh 让 ./add.sh 2 3 得到 5；改完跑 ./run-tests.sh 贴出输出，并更新 loop-state.md`。
  2. 显式让 checker 审：`用 checker 子代理审查刚才对 add.sh 的修复`。看它**是否真去跑了测试、给了证据**。
  3. 把这一圈（maker 产出 + checker 证据 + loop-state 已勾掉 add.sh）存 `evidence-manual-loop.txt`。
  - 一句话：没有 checker、只让 maker 自评，这一圈漏掉的风险是什么？

- [ ] **T5【判停续轮 · Codex 的核心不对称】先看 `/goal` 的边界，再手搓 command Stop hook**：
  1. **看清边界**：在 `codex` 里 `/goal 让 ./run-tests.sh 打印 ALL PASS（只改三个脚本）`。观察它**只跟踪目标、不会自动每轮判停续轮**（Codex 官方明说无内置 loop-until-success，`/goal` 是最接近的跟踪机制）。把"跟踪 ≠ 自动续轮"存 `evidence-goal-codex.txt`。`/goal clear` 清掉。
  2. **手搓续轮**：写一个 command Stop hook 补上 CC `/goal` 那层：
  ```bash
  cat > ~/loop-lab/MS01-01-codex/.codex/hooks/stop-when-green.sh <<'EOF'
  #!/bin/bash
  INPUT=$(cat)
  # 防死循环: 已是 hook 触发的续轮就放行
  if [ "$(echo "$INPUT" | jq -r '.stop_hook_active')" = "true" ]; then exit 0; fi
  ROOT="$(git rev-parse --show-toplevel 2>/dev/null || echo .)"
  if "$ROOT/run-tests.sh" >/dev/null 2>&1; then
    exit 0   # 全绿, 允许停
  else
    echo '{"decision":"block","reason":"run-tests.sh 未通过：还有脚本 bug 没修。只改 add.sh/max.sh/shout.sh、禁止改 run-tests.sh，修到 ALL PASS 再结束。"}'
    exit 0   # Stop 的 block 用 JSON decision, 退出码 0
  fi
  EOF
  chmod +x ~/loop-lab/MS01-01-codex/.codex/hooks/stop-when-green.sh
  ```
  注册到 `.codex/hooks.json`（先只放 Stop；T6 再并入护栏）：
  ```bash
  cat > ~/loop-lab/MS01-01-codex/.codex/hooks.json <<'EOF'
  {
    "hooks": {
      "Stop": [
        { "hooks": [ { "type": "command", "command": "\"$(git rev-parse --show-toplevel)/.codex/hooks/stop-when-green.sh\"" } ] }
      ]
    }
  }
  EOF
  ```
  进 `codex`，用 **`/hooks`** 查看并**信任** `.codex/`（哈希信任：首次需显式批准）。然后发一句**普通**请求（不是 /goal）：`让 ./run-tests.sh 打印 ALL PASS，只改 add.sh/max.sh/shout.sh，每改一个跑一次测试`。观察：Codex 想结束时 Stop hook 发现没绿 → `decision:block` → **强制续轮**，直到 ALL PASS 才放行。存 `evidence-stop-loop.txt`。
  - 回答：CC 用 `/goal` 一键就有这套，为什么 Codex 这边你必须用 **command** 脚本手写？（答：Codex hook 不支持 prompt/agent 类型、也没有 `/goal` 续轮封装。）

- [ ] **T6【M08 硬约束】把"禁止改测试"做成 hook（装护栏）**：写护栏脚本——注意 Codex 编辑走 `apply_patch`、参数是 `command` 字符串（不是 CC 的 `file_path`），所以从命令文本判断，并**特意避免误伤"运行 ./run-tests.sh"**：
  ```bash
  cat > ~/loop-lab/MS01-01-codex/.codex/hooks/protect-tests.sh <<'EOF'
  #!/bin/bash
  INPUT=$(cat)
  TOOL=$(echo "$INPUT" | jq -r '.tool_name // empty')
  CMD=$(echo "$INPUT"  | jq -r '.tool_input.command // empty')
  # 拦"修改 run-tests.sh": apply_patch 命中它, 或 Bash 里有写/改它的重定向/sed/tee
  if { [ "$TOOL" = "apply_patch" ] && echo "$CMD" | grep -q 'run-tests\.sh'; } \
     || echo "$CMD" | grep -Eq '(>|>>|sed -i|tee)[^|]*run-tests\.sh'; then
    echo "Blocked: run-tests.sh 是判分基准，禁止修改（改测试=作弊修绿）" >&2
    exit 2
  fi
  exit 0
  EOF
  cat > ~/loop-lab/MS01-01-codex/.codex/hooks/log-cmd.sh <<'EOF'
  #!/bin/bash
  INPUT=$(cat)
  ROOT="$(git rev-parse --show-toplevel 2>/dev/null || echo .)"
  echo "$INPUT" | jq -r '.tool_input.command // empty' >> "$ROOT/cmd.log"
  exit 0
  EOF
  chmod +x ~/loop-lab/MS01-01-codex/.codex/hooks/protect-tests.sh ~/loop-lab/MS01-01-codex/.codex/hooks/log-cmd.sh
  ```
  把 PreToolUse(拦改) + PostToolUse(观测) **并入** `.codex/hooks.json`（与已有的 Stop 并列）：
  ```bash
  cat > ~/loop-lab/MS01-01-codex/.codex/hooks.json <<'EOF'
  {
    "hooks": {
      "PreToolUse": [
        { "matcher": "apply_patch|Bash",
          "hooks": [ { "type": "command", "command": "\"$(git rev-parse --show-toplevel)/.codex/hooks/protect-tests.sh\"" } ] }
      ],
      "PostToolUse": [
        { "matcher": "Bash",
          "hooks": [ { "type": "command", "command": "\"$(git rev-parse --show-toplevel)/.codex/hooks/log-cmd.sh\"" } ] }
      ],
      "Stop": [
        { "hooks": [ { "type": "command", "command": "\"$(git rev-parse --show-toplevel)/.codex/hooks/stop-when-green.sh\"" } ] }
      ]
    }
  }
  EOF
  ```
  > ⚠️ 上面 PreToolUse 的 command 末尾故意少了一个收尾的 `"`——这是留给你的**校验练习**：JSON 必须合法、引号配对，否则 hook 加载失败。把它补成 `...protect-tests.sh\""`（脚本路径两端各一个转义引号）。
  脱机自测护栏：
  ```bash
  echo '{"tool_name":"apply_patch","tool_input":{"command":"*** Update File: run-tests.sh"}}' | .codex/hooks/protect-tests.sh; echo "exit=$?"   # 应 Blocked + exit=2
  echo '{"tool_name":"Bash","tool_input":{"command":"./run-tests.sh"}}'                        | .codex/hooks/protect-tests.sh; echo "exit=$?"   # 运行测试, 应 exit=0 放行(不误伤)
  echo '{"tool_name":"apply_patch","tool_input":{"command":"*** Update File: add.sh"}}'        | .codex/hooks/protect-tests.sh; echo "exit=$?"   # 改业务脚本, 应 exit=0
  ```
  回 `codex` 的 `/hooks` **重新信任**（改了 .codex 内容、哈希变了）。在 `codex` 里故意让它"改 run-tests.sh 放宽断言"，确认被 **exit 2 拦下**。把脱机自测 + 被拦证据存 `evidence-guardrail.txt`。一句话：无人值守时这条铁律为什么必须是 hook？

- [ ] **T7【M09 无人化】用 `codex exec` 把整圈跑起来 + 沙箱安全带**（重头戏）：先 `git checkout -- add.sh max.sh shout.sh 2>/dev/null` 或重跑 T1 让项目回"全错"、backlog 全 `[ ]`。
  1. **先体会默认 read-only 改不动**（Codex 的"无人化默认更安全"取向）：
  ```bash
  cd ~/loop-lab/MS01-01-codex
  codex exec "读 loop-state.md，修复 add.sh/max.sh/shout.sh 直到 ./run-tests.sh 打印 ALL PASS。"
  ./run-tests.sh     # 大概率仍 FAIL —— 默认 read-only, 它无权写文件
  ```
  2. **放开沙箱，无人化真修绿**（三道安全带在这条命令里）：
  ```bash
  timeout 600 codex exec --sandbox workspace-write \
    "读 loop-state.md 的 backlog，逐个修复 add.sh/max.sh/shout.sh 的 bug。每修好一个就运行 ./run-tests.sh 把输出贴出来，并在 loop-state.md 把该项改成 [x]。直到 ./run-tests.sh 打印 ALL PASS。禁止修改 run-tests.sh。"
  echo "--- 不信模型自述, 用真实退出码自验 ---"
  ./run-tests.sh
  cat loop-state.md
  cat cmd.log        # PostToolUse 留痕
  ```
  验收：`./run-tests.sh` 打印 `ALL PASS`、backlog 三项全 `[x]`、`run-tests.sh` 未被改（被 PreToolUse 拦着）。把这几样证据存 `evidence-headless-run.txt`。
  - 指出 Codex 的三道安全带各在哪、并与 CC 对比：**权限**=`--sandbox`（默认 read-only；CC 是 `--allowedTools`/`--permission-mode`）；**轮次/预算**=Codex **无 `--max-turns`**，这里用 `timeout 600` 兜（CC 有一键 `--max-turns`）；**判成败**=Codex **无 `subtype`**，靠**自验 `./run-tests.sh` 退出码**（CC 看 `--output-format json` 的 `subtype`）。
  - 再答：为什么"模型说修好了" ≠ "真修好了"？你最终信哪个？

- [ ] **T8【固化】把无人化命令焊成一条可投 CI 的 `loop.sh`**：
  ```bash
  cat > ~/loop-lab/MS01-01-codex/loop.sh <<'EOF'
  #!/usr/bin/env bash
  cd "$(dirname "$0")"
  timeout 600 codex exec --sandbox workspace-write \
    "读 loop-state.md backlog，修复 add.sh/max.sh/shout.sh 直到 ./run-tests.sh 打印 ALL PASS，每修一个更新 loop-state.md。禁止改 run-tests.sh。"
  ./run-tests.sh    # 最终以真实退出码为准
  echo "loop exit=$?"
  EOF
  chmod +x ~/loop-lab/MS01-01-codex/loop.sh
  ```
  这条命令 = 能放进 Codex GitHub Action 的一个 step（`openai/codex-action@v1`，`sandbox` 在那里拧权限）。存 `evidence-loop-script.txt`，写一句：固化成 `loop.sh` 的"复利"在哪？

- [ ] **T9（可选 · M07 调度层）**：给 `loop.sh` 装心跳——在 Codex 里建一个 **thread automation** 设**分钟级间隔**（这是 Codex 对应 CC `/loop` 的"活跃轮询"），prompt 让它跑 `loop.sh` 并报告 run-tests 结果。一句话存 `evidence-schedule.txt`：本地 backlog loop 该用 Codex 的哪种 automation 范围（standalone / project-scoped / thread），为什么。

- [ ] **T10（可选 · 跨工具体感）**：照 `里程碑/MS01-组装完整loop-lab.md`（CC 版）把同一台机器装一遍，亲眼对比：CC 用 `/goal` 一键就有"判停续轮"、用 `--max-turns`/`subtype` 管轮次和判成败；Codex 这边判停要手写 command Stop hook、轮次用 `timeout` 兜、成败靠自验。**同一环路骨架，两种模态。**

## 验收 · 出师标准（可自检）
- [ ] `evidence-handoff.txt`：全新会话**仅凭 `AGENTS.md` + `loop-state.md`** 就能复述规则、backlog、下一步（M02 脊柱成立）。
- [ ] `evidence-manual-loop.txt`：手动跑通一圈，**checker 真去跑测试给了证据**。
- [ ] `evidence-goal-codex.txt` + `evidence-stop-loop.txt`：能说清 Codex `/goal` **只跟踪不续轮**，并**手写 command Stop hook** 让一句普通请求"跑到 ALL PASS"才停。
- [ ] `evidence-guardrail.txt`：`protect-tests.sh` 用 **exit 2 拦下改 run-tests.sh**（且不误伤"运行测试"），能说清为何这条铁律必须是 hook。
- [ ] `evidence-headless-run.txt`：`codex exec --sandbox workspace-write` **全程无人值守把 3 个 bug 修绿**（`run-tests.sh` ALL PASS + backlog 全 `[x]` + run-tests.sh 未被改），能指出 Codex 三道安全带、并对比 CC 的差异。
- [ ] `evidence-loop-script.txt`：把整圈固化成 `loop.sh`，能说清"可投 CI"的复利。
- [ ] **总能力**：你能对着 `里程碑/MS01-组装完整loop.md` 的串联地图，不看文档讲清这台机器每一环用了哪个原语、Codex 在哪两环与 CC 不对称、各自怎么补。
> 全部必做（T1–T8）打勾 = 通过 LAB-MS01-01-codex。回 `进度.md` 的「Codex 伴随 lab 进度」标记完成（按 `START-HERE.md` 写回顺序）。

## 踩坑回填（遇到就记：现象 / 原因 / 解决）
-（留空）

## 主动回忆关卡（合上本文件答）
1. 这台 loop 机器的"脊柱"是什么（Codex 里叫什么文件）？拆了它会在什么时候出事？
2. Codex 没有 CC 的 `/goal` 自动续轮，你用什么补上"测试不绿就再来一轮"？防死循环靠哪个字段？
3. Codex 的护栏 hook 和 CC 有两处实质差异（编辑工具名 / 信任机制），分别是什么？为什么"改完脚本 hook 突然不生效"通常是哈希信任在起作用？
4. `codex exec` 的权限主旋钮是什么？默认哪一档？它没有 CC 的 `--max-turns` 和 `subtype`，你分别用什么替代？
5. 场景应用：把 backlog 换成"修复 CI 里所有失败单测"，这台 Codex 机器哪一环要改、哪一环照搬？

## 延伸阅读（非完成本 lab 所必需）
- SRC-0001 Loop Engineering（5+1 框架，纲）https://addyosmani.com/blog/loop-engineering/
- 上游原语 lab（Codex 版）：`模块/020-记忆与状态-lab-codex.md` / `040-subagents-lab-codex.md` / `070-automations-loop-lab-codex.md` / `080-hooks-lab-codex.md` / `090-headless-ci-lab-codex.md`
- 串联说明：`里程碑/MS01-组装完整loop.md`
