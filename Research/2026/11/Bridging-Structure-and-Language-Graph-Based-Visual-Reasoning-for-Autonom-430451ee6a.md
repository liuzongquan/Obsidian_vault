---
title: "Bridging Structure and Language: Graph-Based Visual Reasoning for Autonomous Road Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.20942"
tags: ["CRS", "道路图推理", "小模型微调"]
---

# Bridging Structure and Language: Graph-Based Visual Reasoning for Autonomous Road Understanding

提出图基道路结构化监督，小参数VLM在少量场景下即可提升组合推理。

[阅读原文](https://arxiv.org/abs/2605.20942)

## 内容

arXiv:2605.20942v2 Announce Type: replace
Abstract: Structured road understanding of lane geometry, topology, and traffic element relationships is foundational to safe autonomous driving. While vision-language models (VLMs) offer promising semantic flexibility, they lack the geometric and relational grounding required for precise road reasoning. Conversely, traditional modular systems, e.g., HD maps and topological road graphs, provide structural precision but remain semantically rigid. To bridge this gap, we introduce the Combined Road Substrate (CRS), a graph-grounded framework that makes geometric road structure and open-vocabulary semantics jointly executable in a single representation. CRS enables the automatic generation of compositionally complex and linguistically varied question-answer pairs via recursive graph queries, augmented with a "grounding for free" mechanism that ensures logical traceability to specific map elements, and procedurally extracted chain-of-thought supervision traces. We demonstrate that state-of-the-art VLMs - including large, closed-source models - struggle significantly with structured road reasoning, yet training a small 2- or 4-billion-parameter model with as few as 20 to 80 CRS-enriched scenes yields stable gains in compositional reasoning tasks of varying depth. Analysis of model behavior via verifiable reasoning traces reveals a systematic shift in failure modes: whereas baseline models fail at relational scene understanding, CRS-trained models reduce failures to attribute recognition, suggesting that for structured road reasoning tasks, the lack of structured supervision is a greater limitation than model scale. Project page: https://kth-rpl.github.io/CRS/
