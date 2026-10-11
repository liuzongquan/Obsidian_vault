---
title: "AgentEvolver: System-Wide Self-Evolution Through Task Execution"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 80
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11613"
tags: ["AgentEvolver", "自演化", "SWE-bench"]
---

# AgentEvolver: System-Wide Self-Evolution Through Task Execution

提出AgentEvolver系统级自演化框架，在SWE-bench Pro Public上报告82.08%解决率。

[阅读原文](https://arxiv.org/abs/2610.11613)

## 内容

arXiv:2610.11613v1 Announce Type: new
Abstract: An agent can complete a task without improving how it works. Turning task experience into reusable capability requires connecting the changed component to its evaluation and subsequent use. We present AgentEvolver, a system for developing capabilities during task execution while keeping the foundation model fixed. Eight entity families expose reusable operations, methods, agents, control flow, interfaces, and supporting state to revision through a common versioned lifecycle. A shared Runtime coordinates ongoing work, while persistent planning and recoverable context preserve task direction and supporting evidence. We evaluate task outcomes on SWE-bench Pro Public and examine capability changes in six application cases. The team reports an 82.08\% resolution rate with evolution, exceeding its reported baseline without evolution. The cases show retained capabilities entering later website, game, and research work, while also documenting incomplete objectives and an unsuccessful strategy. These findings distinguish improvement in a reusable component from success on the final task. AgentEvolver provides a concrete basis for studying capability accumulation through execution; independent-task transfer and total development cost remain open questions.
