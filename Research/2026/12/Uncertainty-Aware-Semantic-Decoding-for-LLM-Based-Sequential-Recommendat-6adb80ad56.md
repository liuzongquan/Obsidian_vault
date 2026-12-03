---
title: "Uncertainty-Aware Semantic Decoding for LLM-Based Sequential Recommendation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2508.07210"
tags: ["语义解码", "序列推荐", "不确定性"]
---

# Uncertainty-Aware Semantic Decoding for LLM-Based Sequential Recommendation

提出不确定性感知语义解码USD，Amazon六个数据集HR@3提升18.5%。

[阅读原文](https://arxiv.org/abs/2508.07210)

## 内容

arXiv:2508.07210v2 Announce Type: cross
Abstract: Large language models have been widely applied to sequential recommendation tasks, yet during inference, they continue to rely on decoding strategies developed for natural language processing. This creates a mismatch between text-generation objectives and recommendation next item selection objectives. This paper addresses this limitation by proposing an Uncertainty-aware Semantic Decoding (USD) framework that combines logit-based clustering with adaptive scoring to improve next-item predictions. Our approach clusters items with similar logit vectors into semantic equivalence groups, then redistributes probability mass within these clusters and computes entropy across them to control item scoring and sampling temperature during recommendation inference. Experiments on Amazon Product datasets (six domains) gains of 18.5\% in HR@3, 11.9\% in NDCG@3, and 10.8\% in MRR@3 compared to state-of-the-art baselines. Hyperparameter analysis confirms the optimal parameters among various settings, and experiments on H\&M, and Netflix datasets indicate that the framework can adapt to differing recommendation domains. The experimental results confirm that integrating semantic clustering and uncertainty assessment yields more reliable and accurate recommendations.
