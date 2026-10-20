---
title: "Improving Fake Profile Detection Through Multimodal Learning and Research-Guided Feature Integration"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23926"
tags: ["机器人检测", "多模态", "TwiBot-22"]
---

# Improving Fake Profile Detection Through Multimodal Learning and Research-Guided Feature Integration

在TwiBot-22子集上对比多模态融合与元数据基线，发现元数据单独即高度预测，融合增益有限。

[阅读原文](https://arxiv.org/abs/2610.23926)

## 内容

arXiv:2610.23926v1 Announce Type: cross
Abstract: Fake accounts continue to undermine online platforms, yet it remains unclear whether multimodal learning offers meaningful improvements over strong metadata baselines or graph-based approaches. In this work, we study bot detection by integrating textual, visual, and account metadata signals on the TwiBot-22 benchmark using a subsample of 30,000 users. We propose a multimodal framework combining pretrained textual (XLM-RoBERTa) and visual (CLIP) embeddings with structured account-level features such as follower counts, posting frequency, and account age, and evaluate multiple modality combinations using CatBoost alongside a Relational Graph Convolutional Network (R-GCN). Results show that metadata alone is highly predictive, while multimodal fusion yields only marginal and largely statistically insignificant gains. The graph-based model underperforms classical variants under the subsampled graph conditions of this study. Overall, our findings suggest that under practical constraints, feature quality and metadata richness matter more than fusion complexity.
