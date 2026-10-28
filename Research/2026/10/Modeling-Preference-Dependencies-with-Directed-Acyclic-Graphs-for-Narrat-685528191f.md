---
title: "Modeling Preference Dependencies with Directed Acyclic Graphs for Narrative-Driven Recommendation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37280"
tags: ["PDG-F", "叙事推荐", "偏好依赖图"]
---

# Modeling Preference Dependencies with Directed Acyclic Graphs for Narrative-Driven Recommendation

提出偏好依赖图框架PDG-F，把叙事请求解析为有向无环偏好依赖图并做路径检索与排序，三个领域优于基线。

[阅读原文](https://arxiv.org/abs/2610.37280)

## 内容

arXiv:2610.37280v1 Announce Type: cross
Abstract: Narrative-driven recommendation allows users to express multifaceted needs through free-form text where stated preferences naturally qualify and condition one another. Existing methods typically treat narratives as flat keyword combinations or unconstrained generative queries, failing to capture how complex preferences hierarchically refine and contextualize each other. We propose the Preference Dependency Graph Framework (PDG-F), a narrative-driven recommendation framework centered on explicit preference dependencies. Specifically, PDG-A (PDG-Agent) first parses unstructured requests to organize user preferences and their mutual qualifications into a directed acyclic Preference Dependency Graph (PDG). Through this graph, candidate evidence from the open Web is acquired via directed path retrieval, and final recommendations are determined by topological path ranking. Comprehensive experiments across three diverse domains spanning English and Chinese contexts confirm that PDG-F consistently achieves superior recommendation performance over competitive baselines, open-domain retrieval agents, and frontier language models. Further diagnostic analyses show that our dependency-guided retrieval markedly raises the attainable candidate-pool ceiling, demonstrating the fundamental value of modeling preference dependencies in narrative-driven recommendation.
