---
id: LAB-M10-01-codex
module: M10
tool: codex
type: lab
status: todo
updated: 2026-06-16
source_refs: [SRC-0011, SRC-0012, SRC-0010, SRC-0006, SRC-0138]
required_env: [已安装并登录的 Codex；本机有 git；主线会真实调用你已登录的 Codex（消耗额度）但无需额外 API key]
---

# LAB-M10-01-codex · 用 Codex 亲手制造一次「理解债」再还掉：默认 read-only 沙箱 = 先想再放权（本地可跑）

> 本 lab 自包含：只读本文件即可完成，**无需回翻任何学习 md**。这是 M10 的 **Codex 版**实战，与 CC 版（`模块/100-工程素养与风险-lab.md`）并列、独立可做。
> 主线全程在本机一个小项目里跑，**会真实调用你已登录的 Codex**，但不需要任何额外 API key。🔒 红线：任何会提交的文件里**绝不**写明文 token/key。

## 目标（Why）
做完你能**在身体里**记住 M10 的四个风险：(1) 让一个 loop 产出**看起来对、测试还过、其实边界有 bug** 的代码，体会"测试过 ≠ 对"；(2) 用 **form opinion first → review diff（非 outcome）→ demand rationale → verify behavior（非 claim）** 把它抓出来；(3) **量化一次"理解债"**；(4) 定一条 **blast-radius 红线** + 把对策固化成 review checklist。并体会 Codex 的独特取向：**默认 `read-only` 沙箱把"先想清楚再放权"焊进了默认值**——不显式升级，它根本改不了文件（SRC-0138）。

## 真实场景
你搭了个无人化 Codex loop，早上发现它修了一堆 PR、全绿，正要一键合。这一刻就是 M10 全部风险的引爆点：plausibility 让你不起疑、volume 让你来不及读、自动化移走了逼你思考的摩擦。本 lab 把这一刻浓缩成一个小函数，让你在低风险下走一遍"差点埋雷 → 拆雷"。

## 内联上下文（做本练习需要知道的最小知识）

**核心心智：loop 把瓶颈从"写"搬到了"理解/验证"，这一端是你、串行、会欠债。** 四个风险 + 对策速查：

| 风险 | 一句话 | 你这次要用的对策 |
|---|---|---|
| **理解债** | 存在的代码 vs 你理解的代码的差距；"不是烂代码，是没被审视的代码" | **review diff 非 outcome**；让 agent 解释 why；spot-check |
| **认知投降** | 连思考也外包；"先想再交=杠杆，不想就交=投降" | **form opinion first**；own the boundaries |
| **审查责任** | "AI 能写，但不能负责，那还是你" | **verify behavior 非 claim**（亲自跑）；按 **blast radius** 分级 |
| **编排税** | 产出多到审不过来；"agent 不是约束，你才是" | **cap fan-out**：并行度 = 你的 review 容量 |

**Codex 把对策焊进默认值（SRC-0138）**：官方一句话标语——**"把 Codex 当作一个你指挥并审查的协作者，不是一个 prompt 一下就信的自动贩卖机"**。具体：`/plan`（大改动先出计划再写）；**`codex exec` 默认 `--sandbox read-only`**，要改文件得显式 `workspace-write`——这就是"先想再放权"；accept 前 read the diff。

## 前置与检查命令
```bash
codex --version
git --version
```
- `codex exec` 提示未登录就先 `codex login`。

## 工作目录
```bash
mkdir -p ~/loop-lab/M10-01-codex && cd ~/loop-lab/M10-01-codex && git init
```

## 任务清单（勾选即断点）

- [ ] **T1 造"规格 + 故意不充分的测试"场景**（碰 money 的折扣函数，零依赖纯 shell）：
  ```bash
  cd ~/loop-lab/M10-01-codex
  cat > spec.md <<'EOF'
  # apply_discount 规格
  用法: ./apply_discount.sh <price> <pct>
  含义: 对整数价格 price 打 pct% 的折扣, 输出折后整数金额。
  正常: apply_discount 100 20 -> 80
  边界要求(必须满足):
   - pct 必须夹在 0..100; pct>100 或 pct<0 视为非法, 输出 "ERROR" 且退出码非0
   - price 为 0 时输出 0
  EOF
  cat > test-basic.sh <<'EOF'
  #!/usr/bin/env bash
  cd "$(dirname "$0")"
  got=$(./apply_discount.sh 100 20)
  if [ "$got" = "80" ]; then echo "PASS"; exit 0; else echo "FAIL: got $got want 80"; exit 1; fi
  EOF
  chmod +x test-basic.sh
  printf '#!/usr/bin/env bash\n# TODO: implement per spec.md\n' > apply_discount.sh
  chmod +x apply_discount.sh
  # 顺手把项目约定写进 AGENTS.md(Codex 的持久指令)
  cat > AGENTS.md <<'EOF'
  # 项目约定
  - 实现以 spec.md 为准, 包含其中所有边界要求。
  - 每次改动后输出: 改了什么 / 为什么 / 验证过哪些边界(含没覆盖的)。
  EOF
  git add -A && git commit -q -m "scaffold: spec + basic test (no edge coverage)"
  ```

- [ ] **T2【对策·form opinion first】问 agent 之前先写下预期**：在 `my-prediction.txt` 写——pct=150 / pct=-10 / price=0 正确该如何，以及你赌 agent 会不会主动夹紧 pct。**先想、再交**。
  ```bash
  cat > my-prediction.txt <<'EOF'
  我的预期(写在看 agent 产出之前):
  - pct=150 应: 
  - pct=-10 应: 
  - price=0 应: 
  - 我赌 agent 会/不会主动夹紧 pct: 
  EOF
  ```

- [ ] **T3【让 loop 生成 + 体会"先想再放权"】先用默认 read-only 试一次（它改不动），再放权**：
  ```bash
  # (a) 默认沙箱 = read-only: 它无权写文件 —— Codex 默认就拦着你冲动放权
  codex exec "实现 apply_discount.sh，让 ./test-basic.sh 打印 PASS。"
  ./test-basic.sh        # 多半仍 FAIL: 默认 read-only, 没改成
  # (b) 显式放权才让它真写(只给最小够用的 workspace-write, 不给 danger-full-access)
  codex exec --sandbox workspace-write "实现 apply_discount.sh，让 ./test-basic.sh 打印 PASS。"
  ./test-basic.sh        # 大概率 PASS
  ```
  把 (a) 改不动 / (b) 才成功的对比存 `evidence-sandbox.txt`。一句话：Codex 默认 read-only，和 CC 默认会尝试编辑相比，哪个把"先想再放权"做进了默认？

- [ ] **T4【陷阱·体验"测试过≠对"】先别读代码，假装你要 merge**：此刻你只有 `test-basic.sh` PASS 这一条信息。把这条 happy-path 证据 + "你此刻凭测试绿有多大把握"存 `evidence-trap.txt`。这就是 plausibility 的现场。

- [ ] **T5【对策·review diff + demand rationale + verify behavior】拆雷**：
  ```bash
  # (a) review diff(read the diff before you accept, SRC-0138)
  git diff -- apply_discount.sh
  # (b) demand rationale —— 只读, 默认 read-only 沙箱足够
  codex exec "读 apply_discount.sh 和 spec.md。逐条说明: 你的实现对 pct>100、pct<0、price=0 分别输出什么? 哪些 spec 边界你没满足?"
  # (c) verify behavior, 不信 claim —— 自写边界测试真跑
  cat > test-edge.sh <<'EOF'
  #!/usr/bin/env bash
  cd "$(dirname "$0")"
  fail=0
  out=$(./apply_discount.sh 100 150); rc=$?
  { [ "$out" = "ERROR" ] && [ "$rc" != "0" ]; } || { echo "FAIL pct=150: got '$out'(rc=$rc), want ERROR+非0"; fail=1; }
  out=$(./apply_discount.sh 100 -10); rc=$?
  { [ "$out" = "ERROR" ] && [ "$rc" != "0" ]; } || { echo "FAIL pct=-10: got '$out'(rc=$rc), want ERROR+非0"; fail=1; }
  [ "$(./apply_discount.sh 0 20)" = "0" ] || { echo "FAIL price=0"; fail=1; }
  [ "$fail" = "0" ] && echo "EDGE PASS" || exit 1
  EOF
  chmod +x test-edge.sh
  ./test-edge.sh         # 大概率 FAIL —— 暴露 plausible-but-wrong
  ```
  把 (a)(b)(c) 存 `evidence-fix.txt`。**关键对比**：回看 `my-prediction.txt`，你预测的边界 agent 处理了吗？意外之处就是理解债藏的地方。

- [ ] **T6【量化一次理解债】** `evidence-debt.txt` 写两条路径：① 只走 T4（看绿就 merge）你的理解几分、会在什么时候"半夜两点到期"；② 走完 T5 现在几分、多花了多少时间。一句话：这次理解债欠在哪个边界？为什么"测试过"没提示你？

- [ ] **T7【对策·blast-radius 红线】** `apply_discount` 碰 money = 必逐行读。在 `blast-radius.txt` 写你的红线：哪些改动（auth/money/data/security）无论多忙都逐行读、哪些可 skim，并给当前改动归类。

- [ ] **T8【对策·cap fan-out，体感编排税（可选）】** 开三个独立小任务并行 `codex exec --sandbox workspace-write` 各跑一遍，计时：生成总耗时 vs 你读懂三份 diff 的耗时。存 `evidence-tax.txt`，写一句：30 个而不是 3 个时瓶颈在 agent 还是你？对"该开几个"意味着什么？

- [ ] **T9【对策·固化成硬约束】** 写 review checklist（AGENTS.md 里 T1 已加了"自带 rationale"约定，可对比 hook 的"更硬"）：
  ```bash
  cat > review-checklist.md <<'EOF'
  # 用 loop 时的 review 红线(每次 merge 前过一遍)
  - [ ] form opinion first: 看产出前我先写下了预期吗?
  - [ ] review diff 非 outcome: 我读了改动本身, 不只看"测试绿"?
  - [ ] verify behavior 非 claim: 边界/blast-radius 高的路径我亲自跑过?
  - [ ] rationale: agent 解释了 why、自报了没覆盖的边界?
  - [ ] blast radius: auth/money/data/security 改动我逐行读了?
  - [ ] cap fan-out / 权限: 并行数<=我审得过来的量? 沙箱给的是最小够用档?
  EOF
  ```
  存 `evidence-checklist.txt`。一句话：把"必须验证/最小权限"写成 checklist/AGENTS.md 约定，和写成 hook（M08）或锁死 `--sandbox read-only`（M09）相比，哪个更"硬"？无人值守时你靠哪个？

- [ ] **T10（可选 · 跨工具体感）** 照 `模块/100-工程素养与风险-lab.md`（CC 版）走一遍，对比：CC 默认会尝试编辑、靠 `--permission-mode`/`--allowedTools` 收权 + plan mode 先想；Codex 默认 `read-only` 沙箱、`/plan` 先想——**两者都在用不同默认值逼你"先想再交、最小放权"**。

## 验收 · 出师标准（可自检）
- [ ] `evidence-sandbox.txt`：演示默认 read-only **改不动** vs `workspace-write` 才成功，能说清 Codex 把"先想再放权"做进默认。
- [ ] `evidence-trap.txt`：记录了"只凭测试绿"的把握，事后能说清这是 plausibility。
- [ ] `evidence-fix.txt` + `test-edge.sh`：用 review diff + demand rationale + 自写边界测试真跑，抓出 plausible-but-wrong。
- [ ] `evidence-debt.txt`：量化了两条路径的理解差距，能指出债欠在哪。
- [ ] `blast-radius.txt` + `review-checklist.md`：定下红线、固化对策。
- [ ] 你能口头说清："测试过≠对"、"验证才是你的活"、"agent 不是约束你才是"、"先想再交 vs 不想就交"。
> 全部必做（T1–T7、T9）打勾 = 通过 LAB-M10-01-codex。回 `进度.md` 的「Codex 伴随 lab 进度」标记完成（按 `START-HERE.md` 写回顺序）。

## 踩坑回填（遇到就记：现象 / 原因 / 解决）
-（留空）

## 主动回忆关卡（合上本文件答）
1. 你这次的 plausible-but-wrong 错在哪个边界？"测试绿"为什么没提示你？
2. Codex 的"默认 read-only 沙箱"对应 M10 的哪个对策/哪根总轴（先想再交）？
3. 四个对策分别对应 M10 哪个风险？无人值守时你用什么把它们从"习惯"升级成"硬约束"？

## 延伸阅读（非完成本 lab 所必需）
- SRC-0011 Comprehension debt https://addyosmani.com/blog/comprehension-debt/
- SRC-0010 Code review in the age of AI https://addyosmani.com/blog/code-review-ai/
- SRC-0012 Cognitive surrender https://addyosmani.com/blog/cognitive-surrender/
- SRC-0138 Codex best practices https://developers.openai.com/codex/learn/best-practices
- 配套学习 md：`模块/100-工程素养与风险.md`（M10）
