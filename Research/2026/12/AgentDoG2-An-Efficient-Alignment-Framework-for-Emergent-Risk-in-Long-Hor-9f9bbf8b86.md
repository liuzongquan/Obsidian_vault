---
title: "AgentDoG2: An Efficient Alignment Framework for Emergent Risk in Long-Horizon Agent Tasks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41434"
tags: ["AgentDoG2", "长时程安全", "目标操纵"]
---

# AgentDoG2: An Efficient Alignment Framework for Emergent Risk in Long-Horizon Agent Tasks

提出AgentDoG2长时程智能体安全对齐框架，发布ATBench-Pro与ManipulationArena，评测提速约100倍。

[阅读原文](https://arxiv.org/abs/2611.41434)

## 内容

arXiv:2611.41434v1 Announce Type: new
Abstract: Recent large language model (LLM) agents exhibit promising capabilities on complex long-horizon tasks yet introduce more challenging and covert safety risks. In this work, we propose an efficient framework for characterizing, evaluating, and mitigating these risks in long-horizon agent tasks. Specifically, we update the agentic safety taxonomy to accommodate emergent risks from long-horizon execution scenarios with ATBench-Pro. We further develop ManipulationArena and introduce goal manipulation attack methods, which frequently occur in long-horizon agent tasks. To identify these risks more efficiently, we train AgentDoG2, AgentDoG-Jev, and AgentDoG-Step (0.8B, 2B, 4B, 8B, and 9B parameters) for trajectory- and step-level safety evaluation, outperforming closed-source models (\emph{e.g.,} GPT-6.1-Sol) with almost 100x speedup compared to AgentDoG1.5. Finally, we explore a preliminary safe agentic recursive self-improvement method with AgentDoG for auto-alignment. Extensive experimental results indicate that the AgentDoG2 family and the proposed attack method achieve state-of-the-art performance in diverse and complex long-horizon agentic scenarios. All models and datasets are openly released.
