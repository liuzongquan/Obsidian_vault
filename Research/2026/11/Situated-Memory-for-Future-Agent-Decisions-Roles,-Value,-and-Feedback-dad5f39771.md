---
title: "Situated Memory for Future Agent Decisions: Roles, Value, and Feedback"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37601"
tags: ["情境记忆", "智能体记忆", "MemoryArena"]
---

# Situated Memory for Future Agent Decisions: Roles, Value, and Feedback

提出情境记忆模型，按预期未来损失选择存储并用行动结果修订保留策略，MemoryArena回放中工作流估计器槽位得分73.89%对滚动近因42.84%。

[阅读原文](https://arxiv.org/abs/2611.37601)

## 内容

arXiv:2611.37601v1 Announce Type: new
Abstract: A personal agent must decide what to remember before it knows its next task. The same statement can be approval or advice, depending on who has authority to act. In the situated memory model, the writer compares feasible stores by expected future loss and uses observed action outcomes to revise retention. In paired simulations with a fixed byte budget, changes in authority or error costs reversed some retention choices. In one simulation, verification made outcomes comparable but cost more than it saved. In an exploratory direct-JOIN replay on a MemoryArena travel subset, the mean case-level slot score was 73.89% for the workflow-structure estimator and 42.84% for rolling recency. The replay used family-level cross-validation, complete offline demand labels, and reference plans from completed rounds. Adding cues from the preceding request reduced the gain. Cross-domain transfer remains open.
