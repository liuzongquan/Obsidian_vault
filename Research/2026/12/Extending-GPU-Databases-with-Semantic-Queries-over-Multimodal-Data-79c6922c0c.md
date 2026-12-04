---
title: "Extending GPU Databases with Semantic Queries over Multimodal Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05153"
tags: ["GSQ", "GPU数据库", "语义查询"]
---

# Extending GPU Databases with Semantic Queries over Multimodal Data

提出GSQ在GPU上同进程执行语义查询的关系算子与AI算子，在文本图像音频负载上比调用多模态LLM快两个数量级。

[阅读原文](https://arxiv.org/abs/2612.05153)

## 内容

arXiv:2612.05153v1 Announce Type: cross
Abstract: Data analysts increasingly want to run SQL over unstructured, multimodal data (text, images, audio) with AI operators that filter, classify, extract, score, and join rows using large language models. GPU databases accelerate relational queries by running scans, joins, and aggregations on the GPU. Although there is a natural synergy between the two, surprisingly, these capabilities remain separate: semantic query engines run the relational layer on CPUs, while GPU databases lack first-class support for semantic operators.
We present GSQ, the first engine to address this gap. GSQ runs the relational operators of a semantic query on the GPU together with its AI operators in-process on the same GPU with cheaper, task-specialized, non-generative proxy models wherever possible. Across text, image, and audio workloads, GSQ runs semantic queries up to two orders of magnitude faster than served multimodal LLMs (MLLMs). GSQ broadens the applicability of GPU databases to GPU-native execution of semantic queries.
