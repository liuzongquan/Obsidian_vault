---
title: "EffComp: Efficient Prompt Compression via Hybrid Reinforcement & Supervised Learning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02766"
tags: ["EffComp", "提示压缩", "RAG"]
---

# EffComp: Efficient Prompt Compression via Hybrid Reinforcement & Supervised Learning

用句级抽取式压缩配合混合强化与监督学习，在压缩率与准确率间取得更优权衡。

[阅读原文](https://arxiv.org/abs/2611.02766)

## 内容

arXiv:2611.02766v1 Announce Type: new
Abstract: Prompt compression is aimed at reducing input prompt lengths to enable cheaper, faster, and potentially higher-quality LLM predictions. However, existing prompt compression methods are often limited by modest compression gains, a risk of hallucination, and/or high compression latency. We propose EffComp, an Efficient prompt Compression framework for RAG-based question answering (QA). EffComp employs BERT-style document reranker and sentence selector models to allow fast extractive prompt compression at the sentence level. Its extractive nature prevents hallucinations in the compressed prompts. Additionally, the training process using a hybrid reinforcement and supervised learning approach is designed to optimize the compression ratio while preserving LLM accuracy. Experiments on various QA datasets demonstrate that EffComp outperforms state-of-the-art prompt compression methods achieving the best trade-off between compression ratio and accuracy with minimal latency. This makes it practical for real-world applications.
