---
title: "Parallel Universes for Temporal Evaluation and Knowledge Updating in LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 86
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.00184"
tags: ["平行事件", "SYNAPSE", "知识注入"]
---

# Parallel Universes for Temporal Evaluation and Knowledge Updating in LLMs

提出PARALLELEVENTS基准与SYNAPSE训练框架用于LLM知识插入，QA准确率提升14.23点。

[阅读原文](https://arxiv.org/abs/2609.00184)

## 内容

arXiv:2609.00184v3 Announce Type: replace
Abstract: Large language models (LLMs) rely on static pretraining corpora, resulting in outdated knowledge over time. Existing approaches for evaluating knowledge edits either suffer from rapid contamination or rely on counterfactual edits that conflict with rigid existing knowledge. In this work, we propose a simulation-driven approach for evaluating and training LLMs on knowledge insertions. We introduce PARALLELEVENTS, a benchmark that simulates coherent trajectories of fictional yet realistic future events, enabling controlled evaluation without data contamination or conflicts with existing knowledge. We further propose SYNAPSE, a training framework that leverages model-generated data to integrate new knowledge into model parameters via instruction tuning. This synthetic pipeline enables scalable knowledge integration without costly human-curated data. SYNAPSE improves QA accuracy by 14.23 points over prior methods, indicating that simulation-based synthetic training yields robust, coherent knowledge insertion.
