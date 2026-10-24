---
title: "IfcLLM: Natural Language Querying of IFC Models through Complementary Relational and Graph Representations"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 73
published: "2026-10-24T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.13236"
tags: ["IfcLLM", "IFC模型", "自然语言查询"]
---

# IfcLLM: Natural Language Querying of IFC Models through Complementary Relational and Graph Representations

提出IfcLLM，融合关系与图两种表示并按查询类型路由，30个IFC查询场景最高准确率96%。

[阅读原文](https://arxiv.org/abs/2605.13236)

## 内容

arXiv:2605.13236v3 Announce Type: replace
Abstract: The Industry Foundation Classes (IFC) standard is central to building data exchange across the lifecycle, from design and construction to facility management and Digital Twin integration. In operational settings, stakeholders increasingly require access to building information without specialist knowledge of IFC's complex, deeply nested schema, motivating natural language interfaces. Existing Large Language Model (LLM)-based querying approaches typically rely on a single data representation, which is not equally suited to attribute retrieval and spatial reasoning. We present IfcLLM, a framework that combines complementary relational and graph representations, routing each query type to the more suitable backend. An LLM agent integrates both through iterative retry-and-refine reasoning, recovering from failures without user input. Evaluated on 30 query scenarios across three IFC models, the top-performing configuration achieved 96% accuracy. Results with open-weight LLMs further demonstrate the potential for local deployment in data-sensitive AEC settings.
