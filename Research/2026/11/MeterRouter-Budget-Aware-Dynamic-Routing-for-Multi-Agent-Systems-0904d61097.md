---
title: "MeterRouter: Budget-Aware Dynamic Routing for Multi-Agent Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34327"
tags: ["MeterRouter", "预算感知", "多Agent"]
---

# MeterRouter: Budget-Aware Dynamic Routing for Multi-Agent Systems

论文提出MeterRouter，按查询和预算逐步合成多Agent协作图，在五个基准上以低82%成本达到最强MAS准确率。

[阅读原文](https://arxiv.org/abs/2611.34327)

## 内容

arXiv:2611.34327v1 Announce Type: new
Abstract: Multi-agent systems (MAS) built on large language models (LLMs) outperform single-agent systems, but inter-agent communication incurs substantial token overhead. While assigning a large LLM to every agent is common, it results in inefficient resource utilization, leaving the system far from the Pareto frontier. The cost of answering a query is set jointly by how many agents are recruited, the role and LLM assigned to each, and communication topology among them. Most existing routers treat cost only implicitly rather than as an explicit optimization constraint. A fixed accuracy-cost preference also cannot express how much a caller is willing to pay for a particular query. We introduce MeterRouter, a budget-aware dynamic router that incrementally synthesizes a collaboration graph by selecting each agent's role, LLM, incoming connections, and termination conditioned on the query and a per-query monetary budget. We initialize the router by imitating successful execution graphs, then jointly refine its decisions with a variant of Group Relative Policy Optimization (GRPO) whose reward favors correct answers and penalizes spending and budget overruns. Across five benchmarks and a three-tier LLM pool, MeterRouter is (1) accurate, achieving performance comparable to the strongest MAS; (2) economical, reaching that accuracy at 82% lower cost than the strongest MAS router and extending the accuracy-cost frontier beyond the ceiling of single-agent systems; and (3) controllable, adapting its spending to the specified budget while rarely exceeding it.
