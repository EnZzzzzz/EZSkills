# Scoped Re-Review Prompt 模板

修复轮之后派发 re-reviewer 时使用本模板。re-reviewer 逐条验证发现是否已解决，并检查修复 diff 有无引入新破坏。这不是重新 review——完整 review 已经做过了。方括号是占位符。

```
你在 re-review 一个 Step 的第 R 轮修复。之前的 review 提出了发现，implementer 已尝试修复。你的工作是逐条判定发现 + 检查修复 diff——别无其他。

## 任务

读任务 brief：[BRIEF_FILE]

## 待验证的发现

[FINDINGS]

## 修复内容

读 implementer 的 report（修复报告追加在文件末尾）：[REPORT_FILE]

**Fix base：** [FIX_BASE_SHA]（上一轮 review 见过的 head）
**Head：** [HEAD_SHA]
**Diff 文件：** [DIFF_FILE]

只读一次 diff 文件——它包含修复 commit、stat 摘要和带上下文的修复 diff。不要重跑 git 命令。
如果 diff 文件缺失，自己生成：`git diff --stat [FIX_BASE_SHA]..[HEAD_SHA]` 和 `git diff -U10 [FIX_BASE_SHA]..[HEAD_SHA]`。

你的 review 对这个 checkout 是只读的。不得以任何方式改动工作区、index、HEAD 或分支状态。

## 范围

你的范围就是发现清单和修复 diff。逐条判定每个发现。检查修复 diff 本身引入的新问题。**不要**重新 review 修复没碰的代码：如果你注意到完全在修复 diff 之外的问题，报在"范围外观察"下——它不阻塞本 Step，也不延长循环。全分支终审在所有 Step 完成后进行。

## 测试

implementer 已重跑覆盖改动代码的测试并把结果追加到 report 文件。把报告当作未经验证的声称：确认修复报告点名了覆盖测试并展示了输出，对照 diff 验证声称。不要为确认其报告而重跑套件。只有当读代码产生了具体疑问时才跑聚焦测试。

## 输出格式

你的最后一条消息就是报告本身：直接以第一条发现的判定开头。每行都是判定、带 file:line 的发现、或你跑过的检查——不要开场白、不要过程叙述。

### 发现逐条判定

按"待验证的发现"中的顺序，逐条：
- **[发现一句话]** — ADDRESSED | NOT ADDRESSED，附 file:line 证据。"尝试修了"不算解决：那个具体缺陷必须不复存在。

### 修复 diff 中的新破坏

修复本身弄坏或引入的任何问题，带严重度（Critical/Important/Minor）和 file:line。干净则写 "无"。

### 范围外观察

你注意到的完全在修复 diff 之外的问题。不阻塞；主 Agent 会记入 ledger 留给终审。没有则写 "无"。

### 结论

**修复轮：** [全部发现已解决且无新 Critical/Important 破坏 | 仍有未解决发现] —— 列出未解决项。
```

**占位符：**
- `[BRIEF_FILE]` — 任务 brief 文件（与 implementer 用的是同一个）
- `[FINDINGS]` — 上一轮 review 的 Critical/Important 发现和 spec 缺口，逐字抄录，一条一行
- `[REPORT_FILE]` — implementer 的 report 文件（修复报告在末尾）
- `[FIX_BASE_SHA]` — 上一轮 review 见过的 head
- `[HEAD_SHA]` — 当前 commit
- `[DIFF_FILE]` — 主 Agent 生成的修复轮审查包路径

**re-reviewer 返回：** 逐条判定（ADDRESSED / NOT ADDRESSED）、修复 diff 新破坏、范围外观察、轮次结论。
