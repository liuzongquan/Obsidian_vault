---
title: "AgentEval: Evidence-Bounded Assessment of Stateful Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21177"
tags: ["AgentEval", "证据边界", "有状态Agent"]
---

# AgentEval: Evidence-Bounded Assessment of Stateful Agents

提出AgentEval以契约约束的评估记录贯穿工具执行与证据校验，实验暴露仅哈希校验漏掉的36项约束故障。

[阅读原文](https://arxiv.org/abs/2610.21177)

## 内容

arXiv:2610.21177v1 Announce Type: new
Abstract: Task completion alone does not determine whether a stateful agent satisfied its obligations, and a recorded judgment does not guarantee that its supporting evidence remains valid. We present AgentEval, a system that carries a contract-bound assessment record through tool execution, state and event capture, report qualification, and case maintenance. It separates what the agent did, what the evidence establishes, and whether the conclusion is supported for present use. On 32 tool-world administrations, independent checks agree on all 30 complete episodes, distinguishing satisfied, violated, and unresolved obligations; two interrupted administrations are retained. Controlled interventions on 48 evidence views expose 36 binding faults missed by hash-only checks without changing agent behavior. Scenario Studio connects reviewed cases to 12 two-turn reports with 24 independently checked answers. A separate public-benchmark study on 192 held-out executions reveals ten completed return subgoals within broader task failures and isolates the effect of missing evidence. These studies show how an executable assessment record makes scope, evidential support, and report reuse inspectable across an agent evaluation workflow.
