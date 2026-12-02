---
title: "Jev-GR: Autoregressive Semantic ID Prediction with a Decision LLM for Generative Recommendation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41084"
tags: ["生成式推荐", "语义ID", "Jev-GR"]
---

# Jev-GR: Autoregressive Semantic ID Prediction with a Decision LLM for Generative Recommendation

提出Jev-GR用Qwen骨干与适配器自回归预测语义ID，两数据集Recall@20均超最强基线。

[阅读原文](https://arxiv.org/abs/2611.41084)

## 内容

arXiv:2611.41084v2 Announce Type: replace-cross
Abstract: Large language models (LLMs) have spurred interest in generative recommenders that use item descriptions alongside interaction histories to predict what a user will choose next. Generative recommenders retrieve items by predicting semantic identifiers (SIDs) one symbol at a time. Users who reach the same SID prefix face the same catalog-valid continuations, yet their histories can favor different subtrees. An observed item's path supplies a ranking signal only at prefixes with competing continuations. We propose Jev-GR, which encodes a user's historical SIDs, their corresponding item descriptions, and the current prefix with a Qwen backbone and an OpenJev-initialized adapter. A depth-specific projection scores the valid next symbols from one shared prefix state. Supervised fine-tuning averages each target's loss over its branching positions, and beam search ranks unseen items by the cumulative log probabilities of their paths. On the Amazon Industrial and Scientific and Tools and Home Improvement (5-core) datasets, Jev-GR achieves Recall@20 of 0.0893 and 0.0453, respectively, compared with 0.0721 and 0.0349 for the strongest baseline on each dataset. Ablation study shows that Recall and NDCG fall on both datasets when the adapter is frozen or the loss is normalized by the full SID length.
