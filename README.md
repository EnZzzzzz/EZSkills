# EZSkills

个人维护的 Kimi Code Agent Skills 库，作为 skill 的单一事实源，跨项目复用。

## Skills

### 流程类（按场景互斥触发）

| Skill | 场景 |
| ----- | ---- |
| `planning` | 新功能（feature）/ 重构（refactor）：文档驱动开发流程，先写 SPEC + PLAN 再动工；执行阶段调用 `subagent-driven-development` |
| `issue-fix-flow` | 修 bug / 处理 GitHub issue 的**流程管理**：fix 分支 + 修复/验收角色分离 + 验收合并；根因调查调用 `systematic-debugging`，测试与修复调用 `test-driven-development` |
| `issue-create` | GitHub Issue 规范：何时必须开 issue、必填字段、P0–P3 严重程度标记 |

`planning` 与 `issue-fix-flow` 两个流程**不得混用**：工作的来源是"要做一个新东西/改变结构" → planning；来源是"已有行为有缺陷、有一个待修的 issue" → issue-fix-flow。

### 技术类（被流程类引用，也可独立触发）

| Skill | 场景 |
| ----- | ---- |
| `test-driven-development` | TDD 纪律：先写失败测试、看着它失败、最小实现转绿；Iron Law 与反自我合理化清单 |
| `systematic-debugging` | 系统化调试**方法论**：未定位根因禁止提修复；4 Phase 流程；3 次修复失败必须质疑架构；只管方法，不管流程编排 |
| `subagent-driven-development` | 子 Agent 驱动开发：按 PLAN 逐 Step 派发独立上下文子 Agent、每 Step 双重 review、5 轮熔断、ledger 恢复、全分支终审（含 3 个 prompt 模板） |

技术类三个 skill 裁剪适配自 [obra/superpowers](https://github.com/obra/superpowers)，遵循其 MIT License。

## 接入方式

将各 skill 目录软链到 Kimi Code 用户级 skills 目录（本仓库保持单一事实源，改动即时生效）：

```bash
mkdir -p ~/.kimi-code/skills
for d in /Volumes/DataDrive/proj/my/EZSkills/skills/*/; do
  ln -sfn "$d" ~/.kimi-code/skills/"$(basename "$d")"
done
```

新开 session 后 skill 自动可用，无需同步步骤；修改本仓库中的 skill 后，新 session 直接生效。

## 目录结构

```
skills/
├── planning/SKILL.md
├── issue-create/SKILL.md
├── issue-fix-flow/SKILL.md
├── test-driven-development/SKILL.md
├── systematic-debugging/SKILL.md
└── subagent-driven-development/
    ├── SKILL.md
    ├── implementer-prompt.md
    ├── task-reviewer-prompt.md
    └── re-review-prompt.md
```
