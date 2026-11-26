---
title: "Crucible: Evaluating LLM Agents in Executable Chemistry Research Environments"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34254"
tags: ["Crucible Bench", "化学智能体", "DMTA"]
---

# Crucible: Evaluating LLM Agents in Executable Chemistry Research Environments

发布覆盖DMTA四阶段的化学研究智能体基准，含1078个任务与75个领域工具，最佳模型总分0.545，合成规划与闭环优化最难。

[阅读原文](https://arxiv.org/abs/2611.34254)

## 内容

arXiv:2611.34254v1 Announce Type: new
Abstract: Large language models (LLMs) perform well on chemistry knowledge benchmarks, which mainly assess question answering and isolated tasks. Chemical research, however, requires using specialized tools and interpreting their outputs to obtain chemically valid results. To address this gap, we introduce Crucible Bench to evaluate this ability across all four stages of the design-make-test-analyze (DMTA) cycle. The benchmark contains 1,078 tasks in 12 task families curated from 18 published datasets, covering molecular design, synthesis planning, experimental execution, closed-loop optimization, simulation, and analytical characterization. Agents access 75 domain-specific tools through the Model Context Protocol in seven isolated environments. Sandboxed graders verify the resulting synthesis routes, experimental protocols, and other outputs. Laboratory tasks use robotic simulators or previously measured experimental data. We evaluate 14 LLMs as agents and find that the best achieves an overall score of 0.545, with synthesis planning and closed-loop optimization emerging as the hardest domains. Overall performance does not predict optimization performance well: the model ranked twelfth overall achieves the highest score in closed-loop optimization. Error analysis also shows that agents often submit chemically invalid results despite running their tools successfully. Stronger models benefit more from tool access, but reliable use of chemical software remains a challenge that Crucible Bench can track as models improve.
