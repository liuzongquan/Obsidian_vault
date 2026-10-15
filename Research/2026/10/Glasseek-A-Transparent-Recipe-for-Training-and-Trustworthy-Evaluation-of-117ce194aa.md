---
title: "Glasseek: A Transparent Recipe for Training and Trustworthy Evaluation of DeepSearch Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16998"
tags: ["Glasseek", "深度搜索", "CM-GSPO"]
---

# Glasseek: A Transparent Recipe for Training and Trustworthy Evaluation of DeepSearch Agents

提出全透明深度搜索框架Glasseek，含可验证轨迹构建、CM-GSPO训练与反泄漏评估插件，9B智能体在多数深度研究基准上超越前沿专有智能体。

[阅读原文](https://arxiv.org/abs/2610.16998)

## 内容

arXiv:2610.16998v1 Announce Type: new
Abstract: Deep search enables language agents to solve complex information-seeking tasks through iterative web exploration. However, developing robust open-source agents remains challenging for three reasons. First, opaque trajectory-construction pipelines make training data difficult to audit and reproduce. Second, context compression can create a substantial mismatch between training and inference. Third, agents may retrieve benchmark content from the open web during evaluation, contaminating the results and overstating their performance. To overcome these bottlenecks, we introduce Glasseek, a fully transparent deep search framework spanning the complete development lifecycle, releasing all data, model weights, training recipes, and code. Specifically, for data construction, we establish a verifiable trajectory curation pipeline that systematically generates high-quality exploration paths. For training, we propose Compaction-Managed GSPO (CM-GSPO), which uses the same policy for search and summarization while optimizing only execution sub-trajectories, enabling end-to-end search-policy training across context-compaction boundaries. For evaluation, we conduct the first systematic audit of test-set leakage in open-web agents and release a modular anti-leakage plugin that seamlessly integrates into existing evaluation harnesses. Under this rigorous evaluation protocol, our 9B agent outperforms frontier proprietary agents across almost all deep research benchmarks spanning diverse task types, and achieves the best overall performance among recent open-weight agents, setting a new state of the art at the 9B scale.
