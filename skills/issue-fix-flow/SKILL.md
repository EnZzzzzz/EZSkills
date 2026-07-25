---
name: issue-fix-flow
description: Issue 修复的流程管理：修 bug、处理 GitHub issue 的完整生命周期编排——从 main 开 fix 分支、修复/验收角色分离、TDD 步骤、验收后合并；不写 SPEC/PLAN 文档。只定义"修复工作怎么组织流转"，不定义调试与测试的具体方法（分别委托 systematic-debugging 与 test-driven-development）
whenToUse: 当任务是修复 bug、处理一个已有的 GitHub issue，需要组织整个修复过程（分支、角色、步骤、合并）时。开发新功能（feature）或重构（refactor）不要使用本 skill，改用 planning；"怎么定位根因"是方法问题，不在本 skill 职责内，用 systematic-debugging
---

# Issue 处理流程

适用于修 bug、处理 GitHub issue。**此流程不写 SPEC/PLAN 文档**，轻量直接修。判断依据：来源是"已有行为有缺陷、有一个待修的 issue" → 走本流程；来源是"要做一个新东西/改变结构" → 走 planning skill。**两个流程不得混用。**

## 1. 角色与分支

流程中有两个角色，职责严格分离。**一个 Agent 在一次 Issue 处理中只能认领一个身份**：认领了修复 Agent 就不得参与验收，认领了验收 Agent 就不得修改修复代码；禁止同一 Agent 既修又验。

- **修复 Agent**：从最新 `main` 开独立 fix 分支（命名 `fix/issue-<编号>-<简述>`，如 `fix/issue-12-anthropic-typecheck`），所有改动只提交到该分支，**不得直接改 `main`**。
- **验收 Agent**：不负责写修复代码，只负责验收与合并。确认修复有效后，将 fix 分支合并到 `main` 并删除该分支；验收不通过则退回修复 Agent 继续修，直至通过。

## 2. 步骤（TDD）

修复 Agent 在 fix 分支上执行步骤 1–6：

1. **阅读 issue**：理解上下文、复现方式、影响面（字段规范见 issue-create skill）。
2. **调查根因**：按 **systematic-debugging skill** 的 4 Phase 流程复现并定位根因——未定位根因不得提修复方案；无法复现时在 issue 中回复说明，而不是猜测着修。
3. **确认方案**：基于已定位的根因，确定最小修复方案。
4. **先写测试（TDD，强制）**：动手修复**之前**，按 **test-driven-development skill** 写一个能复现该问题的**失败测试用例**，并看着它因预期原因失败（红）。仅当问题确实无法自动化测试时（如纯 UI 交互），才允许改为在 issue 中写明**明确的验收标准**并向用户确认。
5. **修复**：做最小改动让测试由红转绿，不顺带重构无关代码。commit message 引用 issue 编号（如 `fix: ... (#12)`）。
6. **自验**：新测试通过，且全量测试无回归。

然后验收 Agent 执行步骤 7–8：

7. **验收**：切到 fix 分支，对照 issue 的复现方式确认问题已消除，新测试由红转绿、全量测试通过。不通过 → 退回修复 Agent（步骤 3 起）。
8. **合并与关闭**：验收通过后合并 fix 分支到 `main`、删除 fix 分支，在 issue 中简要说明修复方案后关闭。

## 3. 升级规则

处理 issue 时若发现修复需要**大范围改动或引入新功能**，停止当前修复，转为功能开发流程：调用 planning skill，先写 SPEC + PLAN，在 PLAN 中记录 `关联 issue: #N`。
