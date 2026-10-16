---
title: "PREPING: Zero-Task Agent Memory Construction via Self-Practice"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.13880"
tags: ["PREPING", "Agent记忆", "自练习"]
---

# PREPING: Zero-Task Agent Memory Construction via Self-Practice

提出Preping，在无目标任务前通过提议者引导自生成练习构建程序性记忆，AppWorld部署成本降低2.99倍。

[阅读原文](https://arxiv.org/abs/2605.13880)

## 内容

arXiv:2605.13880v2 Announce Type: replace
Abstract: Agent memory is typically constructed either offline from curated demonstrations or online from post-deployment interactions. However, regardless of how it is built, an agent faces a cold-start gap when first introduced to a new environment without any task-specific experience available. In this paper, we study pre-task memory construction: whether an agent can build procedural memory before observing any target-environment tasks, using only self-generated synthetic practice. Yet, synthetic interaction alone is insufficient, as without controlling what to practice and what to store, synthetic tasks become redundant, infeasible, and ultimately uninformative, and memory further degrades quickly due to unfiltered trajectories. To overcome this, we present Preping, a proposer-guided memory construction framework. At its core is proposer memory, a structured control state that shapes future practice. A Proposer generates synthetic tasks conditioned on this state, a Solver executes them, and a Validator determines which trajectories are eligible for memory insertion while also providing feedback to guide future proposals. Experiments on AppWorld, BFCL v3, and MCP-Universe show that Preping substantially improves over a no-memory baseline and achieves performance competitive with strong playbook-based methods built from offline or online experience, with deployment cost $2.99\times$ lower on AppWorld and $2.23\times$ lower on BFCL v3 than online memory construction. Further analyses reveal that the main benefit does not come from synthetic volume alone, but from proposer-side control over feasibility, redundancy, and coverage, combined with selective memory updates.
