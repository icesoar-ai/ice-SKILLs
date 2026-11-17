---
name: dev-flow
description: OpenSpec 全流程编排：explore 探索讨论 → proposal → 设计评审循环 → apply 实施 → 代码评审循环。每轮评审（含每轮复审）一律派 subagent、主对话只修复不自审、多轮循环到通过。当用户说「按流程」「走开发流程」「dev flow」，要求「派出 subagent review」，或要在流程阶段间推进（如「review 通过后进入实施」）时使用。也支持从任意单阶段直接进入。
---

# OpenSpec 开发流程编排

五个阶段，一条铁律：**每阶段出口停下来，等用户指令；只有用户事先授权的衔接才自动续。**

| # | 阶段 | 执行方式 | 出口条件 |
|---|---|---|---|
| 1 | explore | 调 `openspec-explore` skill，与用户多轮讨论定方案 | 方案确定，用户认可 |
| 2 | proposal | 调 `openspec-propose` skill 产出 artifacts | validate 通过 |
| 3 | 设计评审 | 下方 review 循环，审 proposal / design / specs delta / tasks | pass + 用户点头 |
| 4 | apply | 调 `openspec-apply-change` skill 实施 | tasks 全勾 + gate 通过（项目有则跑） |
| 5 | 代码评审 | 同一 review 循环，审实际代码 diff | pass + 用户点头 |

收工（阶段 5 通过后）：按项目 AGENTS.md 的收工协议执行（如 openspec:gate、archive、提交规范）。

## 推进规则

1. **默认等点头**：每阶段出口 = 报告结果 + 列出待用户决策项，然后停。禁止自动进入下一阶段。
2. **授权衔接**：用户事先说过衔接语句（如「review 通过后直接进实施」「完成开发后直接 review」）→ 执行到该衔接时自动续，开头一句话说明「按你的授权进入 X」。授权只覆盖用户明说的那个衔接、只在当前这项工作内有效，不外推到其他衔接或下一个任务。
3. 拿不准算不算授权 → 停下问。
4. **从任意阶段进入**：用户不必从头走。用户说清要哪个阶段（或给出 change 名 / 当前上下文）就从那进。用户说「继续流程」时：用 `openspec list --json` 与 tasks.md 勾选状态判断所处阶段，报告后继续。
5. 阶段 1→2 衔接：explore 的讨论结论必须先落成文字（讨论稿 / 设计要点），作为 proposal 的输入直接带上，不让结论散在对话里。

## Review 循环（阶段 3 与 5 共用）

分工：reviewer（subagent）只审不改；修复一律由主对话完成；循环到 pass。

**铁律——每轮评审都派 subagent**：首轮、复审、第 N 轮，无一例外。主对话负责修复与编排，永不自己充当 reviewer；主对话自查的结论不算 verdict，不得据其宣布 pass。

### 派遣 reviewer

- **数量不固定**：按改动面定——delta 涉及的 capability 数、跨模块程度、设计/代码复杂度。常见 1~3 个，可并行派出。
- reviewer 在 prompt 中声明「只审不改」。
- 阶段 3 审查对象：change 目录下 proposal.md / design.md / specs delta / tasks.md + 相关主 specs 基线。
- 阶段 5 审查对象：实际代码改动（git diff / 改动文件清单）+ 对应 delta specs。reviewer 必须看 diff 本身，不能只看 tasks.md 勾选状态。
- reviewer prompt 必含两样：①「先读项目 AGENTS.md（或 CLAUDE.md），提取本项目检查项（TDD 纪律、lint、敏感配置、数据出参等红线）逐条对照」；②下方「证据纪律」与「verdict 格式」原文。

### 证据纪律（原文放进 reviewer prompt）

1. 每条结论给 `file:line` 证据；无证据不下结论。
2. 数字断言给可复现口径（遍历范围、命令），不给凭印象的数字。
3. 引用同名文件时带全路径限定，防止审错副本。
4. 断言引用某文档章节号前，先 grep 该章节号的全部指针方，确认指向存在。

### verdict 格式（原文放进 reviewer prompt）

- 每条 finding 一行：`[P0|P1|P2|P3] 一句话结论 — file:line — 修复方向`
- P0/P1 = 必须修；P2/P3 = 可挂账。
- 末尾独立一行：`verdict: pass` 或 `verdict: fail`（pass = 无 P0/P1）。

### 修复循环

1. 主对话逐条修复全部 P0/P1。
2. P2/P3 逐条问用户：修，或登记台账（每项附不修原因与后续入口）。
3. 复审同样派 subagent，主对话不自审：修复面小 → SendMessage 续用同一 reviewer subagent（保留上下文，只发增量）；修复面大或跨文件 → 新派 reviewer 看全量；原 reviewer 无法续用（会话已结束等）也必须新派一个，不得由主对话代审。
4. 循环直到 `verdict: pass`。

### pass ≠ 验收

评审 pass 后：报告通过 + P2/P3 台账 + 待用户决策项 → 停，等发令。评审通过不等于可以进入下一阶段；推进只看用户的点头或授权。

## 与 openspec-* skill 的关系

本 skill 只做编排与评审协议。explore / propose / apply / archive 的机械步骤执行时调用对应 skill（`openspec-explore` / `openspec-propose` / `openspec-apply-change` / `openspec-archive-change`）；与它们的细节冲突时，以对应 skill 为准。
