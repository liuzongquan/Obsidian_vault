---
title: "Neural Agent Compiler: Learning to Schedule Soft Dependencies"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29262"
tags: ["软依赖调度", "Agent编译器", "NAC"]
---

# Neural Agent Compiler: Learning to Schedule Soft Dependencies

论文提出Neural Agent Compiler学习调度Agent的软依赖，在AppWorld完成276/417项任务。

[阅读原文](https://arxiv.org/abs/2611.29262)

## 内容

arXiv:2611.29262v1 Announce Type: new
Abstract: Large language model agents accomplish complex tasks by coordinating multiple reasoning steps and tool operations, which form dependencies among their operations. Existing orchestration methods primarily consider hard dependencies that determine when an operation can legally begin, but overlook soft dependencies, i.e., information that is not required for execution but may improve an already executable operation. We identify soft-dependency scheduling as an important problem in agent execution. To this end, we introduce Neural Agent Compiler (NAC), a learned scheduler that predicts the task-quality and resource consequences of three execution modes and selects the highest-utility legal mode at a scheduling boundary. NAC represents the executable continuation, pending information event, and resource state in a shared memory, and uses a utility function to adapt the consequence predictions to different resource preferences. Across AppWorld, WebShop, and $\tau^2$-bench, NAC achieves 276/417 AppWorld task completions, a 74.69 WebShop Task Score, and 59/100 $\tau^2$-bench successes. Additional studies show that the learned scheduler reduces execution work, establishing soft-dependency scheduling as a promising solution for orchestrating tool-using agents.
