---
title: "COMPASS: Routing via Capability-Oriented Model Profiling with Adaptive Search, Selection, and Tool Use"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27822"
tags: ["COMPASS", "LLM路由", "成本优化"]
---

# COMPASS: Routing via Capability-Oriented Model Profiling with Adaptive Search, Selection, and Tool Use

提出Agent式路由器COMPASS，借工具收集性能与成本证据选模型，准确率69.85%且调用成本低于基线。

[阅读原文](https://arxiv.org/abs/2610.27822)

## 内容

arXiv:2610.27822v1 Announce Type: new
Abstract: LLM routing aims to select a capable model at low cost, but specialized routers can require updates as models and tasks change. We propose COMPASS, an agentic router in which an LLM follows a routing recipe, gathers performance and cost evidence through tools, and optionally inspects candidate answers before selecting a model. Our evaluations on LLMRouterBench and DeepSWE show that agentic routing can improve accuracy and lower model-call cost relative to specialized and trained routing baselines, without routing-specific training. On LLMRouterBench, COMPASS reaches 69.85% accuracy at \$139.57, compared with RLCascadeRouter's 69.14% at \$180.22. On DeepSWE under fixed five-fold cross-validation, it reaches 78.1% at \$215, compared with 74.1% at \$500 for the best single model. COMPASS also supports routing across benchmarks and adapts to an expanded model pool by reading new evaluation records, without changing the router's weights or prompt.
