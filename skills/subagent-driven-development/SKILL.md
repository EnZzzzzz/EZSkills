---
name: subagent-driven-development
description: 子 Agent 驱动开发：按 PLAN 逐 Step 派发独立上下文的 implementer 子 Agent，每个 Step 后做双重 review（spec 合规 + 代码质量），修复循环 5 轮熔断，最后全分支终审。含 ledger 恢复机制与 prompt 模板
whenToUse: 当手中已有评审通过的 PLAN.md（planning skill 产出），要在当前 session 中执行其中的 Step 时
---

# Subagent-Driven Development

按 PLAN 执行：每个 Step 派发一个**全新**的 implementer 子 Agent，完成后派发 reviewer 做双重 review（spec 合规 + 代码质量），全部 Step 完成后做一次全分支终审。

**核心原则**：全新子 Agent per Step + 每 Step review + 终审 = 高质量、快迭代。

**为什么用子 Agent**：子 Agent 拥有隔离的上下文。你精确构造它所需的指令和材料，它就能保持专注。它不应继承你的 session 历史——你给它什么它才知道什么。这也把你自己的上下文留给协调工作。

**连续执行**：不要在 Step 之间停下来问用户"要不要继续"。只有三种情况可以停：无法解决的 BLOCKED、真正无法推进的歧义、全部完成。

## Setup

1. **禁止直接在 `main` 上开发**——在功能分支上工作，除非用户明确同意。
2. **ledger**：对话记忆扛不过上下文压缩（compaction），主 Agent 失忆后把已完成 Step 重新派发是最贵的事故。在 plan 目录下建 `ledger.md`，第一行写 `# SDD ledger — plan: <PLAN.md 路径>`。ledger 随代码 commit。发现已有 ledger 且首行就是本 plan → 带 `complete` 标记的 Step 已完成，**不要重派**，从第一个未完成的 Step 继续。压缩后，信 ledger 和 `git log`，不信自己的记忆。
3. **双轨进度分工**（与 planning skill 的约定）：
   - `PLAN.md` 的 Step checkbox = **面向人**的进度，验收通过后勾 `done`
   - `ledger.md` = **面向 Agent** 的执行细节：commit 范围、修复轮次、parked findings，是压缩恢复和终审的输入
4. 通读 PLAN.md 一遍，为每个 Step 建 todo。
5. **派发前批量冲突扫描**：通读 PLAN，按三个方向找问题——① Step 之间的矛盾、plan 明确要求但 review 标准会判为缺陷的内容（如"写一个不断言的测试"）；② plan 与代码库现状的冲突（被改/被删导出的全部消费方是否都有迁移 Step 或兼容方案、plan 给出的签名是否够后续 Step 用）；③ plan 依赖的第三方库特性是否有依据（API 存在性、资源获取方式）。把所有发现**一次性**提给用户裁决，不要执行中每发现一个打断一次。扫描干净就直接开始。

## 模型选择

用能胜任该角色的**最弱**模型，控制成本和速度。**派发时必须显式指定模型**——不指定会继承 session 模型（通常是最强最贵的），静默违背本节。

| 任务类型 | 模型 |
| -------- | ---- |
| 机械实现（独立函数、规格明确、1-2 个文件、plan 里已给出完整代码） | 经济型 |
| 集成与判断（多文件协调、模式匹配、debug、review） | 标准型 |
| 架构与设计、全分支终审 | 最强可用模型 |
| 修复循环第 4-5 轮 | 比卡住的 implementer 至少高一档 |

**轮次比单价重要**：便宜模型在多步任务上常花 2-3 倍轮次，总成本反而更高。reviewer 和按文字描述工作的 implementer 以标准型为地板；plan 文本已含完整代码时实现就是誊写+测试，用经济型。

## 任务循环

你粘贴进 dispatch prompt 的一切、子 Agent 打印回来的一切，都会在你的上下文里驻留到 session 结束。**所有制品都用文件交接，不要粘贴内容。**

### 1. 派发 implementer

派发前记录 BASE（`git rev-parse HEAD`），review 审查包和修复轮 diff 都要用它。

- **brief 文件**：把 PLAN.md 中该 Step 的完整文本提取写到 plan 目录下 `task-<N>-brief.md`。brief 是需求的唯一来源，精确值（数字、魔法字符串、签名、测试用例）只出现在 brief 里。**绝不让子 Agent 读整个 PLAN.md。**
- **dispatch 内容**（五要素）：① 一句话说明这个 Step 在项目中的位置；② brief 路径（"先读这个，它是你的需求"）；③ 之前 Step 产出的、brief 不可能知道的接口和决策；④ 你对 brief 中歧义的裁定；⑤ report 文件路径和报告契约。
- **report 文件**：`task-<N>-report.md`（与 brief 同目录），implementer 把完整报告写进去，只向你返回短契约。
- 不要把之前 Step 的累积总结粘进 dispatch——新子 Agent 只需要它的任务、它触及的接口、全局约束，别的都不需要。
- 记录 implementer 的 agent id——修复循环 1-3 轮要 resume 它。
- **绝不并行派发多个 implementer**（会冲突）。

模板：`implementer-prompt.md`（本 skill 目录下）。

### 2. 处理报告（四种状态）

- **DONE**：生成审查包并派发 task reviewer。
- **DONE_WITH_CONCERNS**：先读 concerns。涉及正确性或范围的，先处理再 review；只是观察性意见（如"这个文件在变大了"），记下来继续 review。
- **NEEDS_CONTEXT**：补上缺失的上下文，重新派发。
- **BLOCKED**：评估原因——上下文不够 → 补上下文同模型重派；需要更强推理 → 换更强模型重派；任务太大 → 拆小；plan 本身错了 → 上报用户。

**绝不**无视升级、或不做任何改变让同一模型硬重试。implementer 说卡住了，就必须有什么东西改变。

implementer 提问（开始前或中途）时，清晰完整地回答，不要催它赶紧实现。

### 3. 任务 review（每个 Step 必做，不可跳过）

reviewer 给出两个结论：**spec 合规** 和 **代码质量**，缺一不可。implementer 的自查不能替代 review。

- **审查包用文件交接**：`git log --oneline BASE..HEAD`、`git diff --stat BASE..HEAD`、`git diff -U10 BASE..HEAD` 重定向到 plan 目录下 `task-<N>-review.md`，把路径给 reviewer。审查包不进你的上下文。BASE 用派发前记录的那个，**绝不用 `HEAD~1`**（多 commit 的 Step 会被静默截断）。
- **reviewer 三输入**：brief 路径、report 路径、审查包路径，外加约束本 Step 的全局约束（从 SPEC/PLAN 逐字抄精确值和组件间关系）。
- 不要加开放式指令（"检查所有调用方"）；不要让 reviewer 重跑 implementer 已跑过的测试；**不要预断**——绝不指示 reviewer 忽略某类问题，你觉得是误报就让它提出来，在修复循环里裁决。
- **测试触达检查**：reviewer 必须确认被改代码落在某个测试的执行路径上。入口装配层（`main.tsx`、Provider、启动脚本）最容易出现"测试全绿但一启动就崩"——改动了这类代码却没补挂载/冒烟测试的，按 spec ❌ 进修复循环。
- reviewer 可能报 "⚠️ 无法从 diff 验证" 的项：不阻塞 review，但你必须在标 done 前逐条自己核实；确认是真缺口就当 spec ❌ 进修复循环。

模板：`task-reviewer-prompt.md`。

### 4. 修复循环（5 轮熔断）

触发条件：spec ❌、任何 Critical/Important 发现、或你核实为真缺口的 ⚠️ 项。

两条立即出口：

- **Minor 发现**：记入 ledger（`Step <N>: minor (deferred): <一句话>`），终审时统一分诊。Minor 不进循环。
- **plan-mandated 发现**（或与 plan 文本冲突的发现）：把发现和 plan 文本一起给用户裁决哪个为准。不擅自驳回，也不派一个违背 plan 的修复。

其余进入循环。**一轮 = 一次修复派发 + 一次 scoped re-review，每 Step 最多 5 轮：**

- **第 1-3 轮**：resume 原 implementer，把未解决发现逐字发给它。它的上下文还在，最了解任务和自己的选择。
- **第 4-5 轮**：换**全新** implementer + 更强模型，带 brief 路径、report 路径、未解决发现和这个框架："之前的 implementer 尝试了 N 次，现在归你。读 report 文件了解试过什么。"能撑过 3 轮的循环通常说明原 implementer 看不见自己的问题。
- **每轮**：implementer 修复、重跑覆盖改动代码的测试、把修复报告**追加**到同一 report 文件。你确认修复报告含覆盖测试、命令、输出三件套后，用 `git diff`（上一轮 review 见过的 head 到当前 HEAD）生成新审查包，派发 scoped re-review（模板：`re-review-prompt.md`）。re-reviewer 只逐条判定 ADDRESSED / NOT ADDRESSED + 检查修复 diff 有无新破坏；修复 diff 之外的新观察记 ledger，不延长循环。
- **绝不自己在主 session 里修发现**——你的上下文要留给协调，且主 Agent 的修复跳过 review。
- 每轮后记 ledger：`Step <N>: fix round <R>/5 (<X> addressed, <Y> open — <发现一句话>; commits <a>..<b>)`

**熔断**：第 5 轮 re-review 仍有未解决发现时，停止派发，由你逐条裁决（你握着 plan 和跨 Step 上下文）：

- reviewer 错了或有争议 → park：`Step <N>: parked — <发现> — ruling: <代码成立的理由>`，终审可见双方。
- 是真的但下游没有依赖 → 同样 park，ruling 写明"真实但延期"。
- **真的且承重**（后续 Step 依赖它，或暴露 plan 缺陷）→ 停止：记 `Step <N>: BLOCKED — <原因>`，带发现、冲突的 plan 文本、修复历史上报用户。

只在熔断时裁决，提前裁决等于变相预断。每条裁决都是 ledger 条目，**禁止静默丢弃**。

### 5. 完成 Step

review 干净（或熔断后所有未解决项都已 park 带 ruling）时：

- ledger 记 `Step <N>: complete (commits <base>..<head>, review clean)` 或 `(<K> parked)`
- PLAN.md 对应 Step checkbox 勾 `done`，随代码一起 commit
- 标 todo 完成，进入下一个 Step

**走查/冒烟类 Step 的证据要求**：标 done 前 report 必须含验收证据（命令输出、截图、DevTools 观察记录），不能只凭 implementer 的口头声明勾 checkbox——"页面能打开"这种结论必须真的打开过。

有未修复也未 park 的 Critical/Important 发现时，绝不进入下一个 Step。

## 终审（全分支 review）

全部 Step 完成后：

1. 用 `git merge-base main HEAD` 得 MERGE_BASE，生成全分支审查包（`git log` + `git diff`），派发**最强可用模型**的 reviewer，复用 `task-reviewer-prompt.md` 模板，并把 ledger 里的 deferred minor 和 parked 条目给它分诊（哪些必须合并前修）。
2. **运行时冒烟核实**：终审不能只看 diff 和测试。逐个核实 PLAN 各 Phase 完成标准里的运行时冒烟有真实证据（report 中的命令输出/截图）；凡分支改动了应用装配层（入口、Provider、启动脚本、构建配置），亲自做一次启动冒烟（dev 或 build 产物能启动、首屏正常渲染）。冒烟不通过 = 终审不通过，与测试是否全绿无关。
3. 终审有发现 → 派**一个**修复子 Agent 带完整发现清单（不要每个发现派一个），然后恰好一次 scoped re-review。残留发现按熔断规则裁决。
4. 终审干净 → 按 planning skill 的归档流程收尾（文档目录移入 `docs/archive/`）。

## 反自我合理化

| 借口 | 现实 |
| ---- | ---- |
| "spec 差不多合规了" | reviewer 找到 spec 缺口 = 没完成。只有修复和熔断裁决两个出口 |
| "我自己改快，派发是开销" | 主 Agent 的修复污染上下文且跳过 review。Resume implementer |
| "再来一轮就会收敛" | 过了熔断，轮次不收敛——失败是结构性的。裁决并路由 |
| "这条发现明显是错的，我直接丢掉" | 只在熔断时裁决，且每条 ruling 都是 ledger 条目。禁止静默丢弃 |
| "修复很小，跳过 re-review" | 没 review 的修复是 regression 的来源。每轮都以 scoped re-review 收尾 |
| "ledger 记账是开销" | ledger 是唯一能扛过 compaction 的东西。没有它的主 Agent 曾把整串已完成 Step 重派一遍 |
| "测试全绿，不用真的启动" | 测试可能从未触达被改的装配层代码。"全绿但白屏"真实地发生过——冒烟与测试互相不能替代 |

---

*裁剪适配自 [obra/superpowers](https://github.com/obra/superpowers) 的 `subagent-driven-development` skill（MIT License），同目录下 3 个 prompt 模板亦为适配版本。*
