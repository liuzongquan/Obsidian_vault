---
title: "ZOMP: Zeroth-Order Multi-Modal Prompt Tuning for Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.08060"
tags: ["ZOMP", "零阶优化", "提示微调"]
---

# ZOMP: Zeroth-Order Multi-Modal Prompt Tuning for Vision-Language Models

提出ZOMP，仅用前向loss查询做多模态提示调优，5000次查询下13数据集16-shot平均准确率68.2%，较ZIP提升6.0点。

[阅读原文](https://arxiv.org/abs/2608.08060)

## 内容

arXiv:2608.08060v2 Announce Type: replace
Abstract: Prompt tuning adapts vision--language models with few trainable parameters, but computing their gradients still requires backpropagation through frozen encoders. We introduce ZOMP, a forward-only method for deep multimodal prompt tuning under a limited loss-query budget. ZOMP combines shared prompt factors with a budget-indexed rank schedule and gradient-correction momentum. Early updates search a rank-one subspace; later updates activate additional components without discarding the existing optimizer state. With 5,000 training-loss queries, ZOMP achieves 68.2\% average 16-shot accuracy across 13 datasets, improving on ZIP by 6.0 points, alongside gains in base-to-new and distribution-shift generalization. On five image--text retrieval datasets, it outperforms four derivative-free baselines at both training sizes, improving average bidirectional Recall@1 over BPT-VLM by 2.63 points. An exploratory five-benchmark language diagnostic comparison examines caption discrimination beyond the retrieval galleries. Component, modality, depth, and budget studies characterize the method's benefits. ZOMP requires an internal-prompt inference interface and reduces allocated training memory relative to a matched-architecture first-order reference.
