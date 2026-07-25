---
name: planning
description: 功能开发流程（文档驱动）：新功能（feature）与重构（refactor）必须文档先行，先写 SPEC + PLAN、评审通过后才动工，含 Phase/Step 拆分规范；执行阶段调用 subagent-driven-development
whenToUse: 当任务是开发新功能（feature）、做重构（refactor）、或需要把一个大需求拆解为可执行计划时。修 bug、处理 GitHub issue 不要使用本 skill，改用 issue-fix-flow
---

# 功能开发流程（文档驱动）

适用于新功能（feature）和重构（refactor）。判断依据：工作的来源是"要做一个新东西/改变结构" → 走本流程；来源是"已有行为有缺陷、有一个待修的 issue" → 走 issue-fix-flow skill。**两个流程不得混用。**

## 1. 核心原则

- 所有 feature 和 refactor 必须**文档先行**：先写文档、评审通过后才动工，文档是需求的唯一传递载体。
- 文档语言：中文；技术术语、标识符保持英文。
- 代码注释、commit message 遵循项目已有约定。

## 2. 文档结构与命名

- 目录：`docs/{feat|refactor}_YYYY-MM-DD_<kebab-case-name>/`
- 每个目录包含两个文件：
  - `SPEC.md` — What & Why：需求背景、目标、范围（含明确的非目标）、设计要点。评审通过后相对稳定，变更需在文中记录。
  - `PLAN.md` — How & 进度：Phase 清单表（Phase / 目标 / 预计 Step 数 / 依赖 / 状态）+ 每个 Phase 的准入条件、完成标准 + Step 明细。

**小型 refactor 简化**：改动 ≤ 2 个文件且无行为变化时，允许只写 PLAN、不拆 Phase（单个 Step 列表即可）。超出此阈值走完整流程。

## 3. Phase / Step 规范

- **Phase**：粒度较大的功能单元，必须有明确的完成标准和准入条件，Phase 之间声明依赖关系。
- **Step**：粒度较小的执行单元，按 10–15 分钟工作量估算拆分（**软约束**）。硬性要求：每个 Step 必须有**独立可验证的交付物和验收标准**（checkbox 形式）。
- Step 元信息：预估时间、依赖 Step、状态（`pending` / `in_progress` / `done`）。

## 4. 执行工作流

PLAN 评审通过后，按 **subagent-driven-development skill** 执行：每个 Step 派发独立上下文的 implementer 子 Agent（写代码须遵守 **test-driven-development skill**），每 Step 后做双重 review（spec 合规 + 代码质量），修复循环 5 轮熔断，全部 Step 完成后全分支终审。具体流程、prompt 模板和裁决规则以该 skill 为唯一标准，本节不重复。

**双轨进度分工**：

- `PLAN.md` 的 Step checkbox = **面向人**的进度：**只有验收通过后才能把 Step 状态改为 `done`**，并随代码一起 commit。
- plan 目录下的 `ledger.md` = **面向 Agent** 的执行细节（commit 范围、修复轮次、parked findings），是上下文压缩后的恢复依据和终审输入，随代码 commit。

**归档**：全部 Phase 完成并验收后，将整个文档目录（含 `ledger.md` 及各 Step 的 brief/report/review 文件）移动到 `docs/archive/`，保持 `docs/` 只含进行中的工作。

## 5. 计划外发现与阻塞

开发中发现不在当前 PLAN 内的问题（bug、技术债、优化点），或遇到需求不清、方案分歧、外部依赖缺失等阻塞时，按 issue-create skill 的规范开 issue，然后继续当前工作，不打断。
