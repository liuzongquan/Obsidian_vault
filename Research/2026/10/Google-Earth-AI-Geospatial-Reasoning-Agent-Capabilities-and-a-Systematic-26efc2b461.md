---
title: "Google Earth AI Geospatial Reasoning Agent: Capabilities and a Systematic Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 86
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15750"
tags: ["Google Earth", "地理空间推理", "Gemini"]
---

# Google Earth AI Geospatial Reasoning Agent: Capabilities and a Systematic Evaluation

介绍Google Earth AI地理空间推理智能体GRA，结合Gemini、数据源、模型和工具，并发布GeoExpertQueries等基准。

[阅读原文](https://arxiv.org/abs/2610.15750)

## 内容

arXiv:2610.15750v1 Announce Type: new
Abstract: Google Earth AI is a family of geospatial AI models, together with an agent that orchestrates them. We present this agent, Google Earth AI's Geospatial Reasoning agent (GRA), a Gemini-powered research system that combines geospatial data sources, foundation models, and tools to answer questions about our planet. GRA organizes these into modular domain skills and pairs them with upfront geospatial planning to decompose complex queries into multi-stage workflows. Evaluating such systems is hard: real-world problems admit multiple valid workflows, require data discovery across large catalogs, and rely on evolving ground truth. We introduce two benchmarks and release their development splits. GeoExpertQueries poses complex analytical problems grounded in practitioner use cases and refined by geospatial experts; each is paired with a consensus golden workflow from three independent experts and scored by a human-validated, tool-agnostic autorater. GeoKTools consists of templated queries with deterministic reference solvers that systematically vary the number of required tool types. We also use two external benchmarks, CBGB and UnivEARTH; the latter we find to be saturated. To isolate the contribution of GRA's tools and its agentic orchestration, we compare four configurations, each with Gemini 3.1 Pro and 3.8 Flash: a standalone LLM, the LLM with basic tools, the LLM with GRA's skills and tools but without its upfront planning and execution guidance, and GRA itself. With at most basic tools, an advanced model recovers much of the answer on templated queries but satisfies only a small fraction of the expert workflows on open-ended problems; GRA performs well on both. The largest step comes from GRA's skills and tools; on open-ended problems, its planning and execution guidance add a further gain with Gemini 3.8 Flash, letting Flash match or exceed Pro at lower cost.
