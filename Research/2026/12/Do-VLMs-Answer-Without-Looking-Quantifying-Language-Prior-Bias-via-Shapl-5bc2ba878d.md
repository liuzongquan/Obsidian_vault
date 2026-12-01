---
title: "Do VLMs Answer Without Looking? Quantifying Language Prior Bias via Shapley Attribution"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40609"
tags: ["LPB", "语言先验偏差", "Shapley"]
---

# Do VLMs Answer Without Looking? Quantifying Language Prior Bias via Shapley Attribution

提出LPB指标与Seq2SHAP加速估计，逐token量化VLM预测受语言先验驱动程度，AUROC达0.835并可作微调目标。

[阅读原文](https://arxiv.org/abs/2611.40609)

## 内容

arXiv:2611.40609v1 Announce Type: cross
Abstract: Vision-Language Models (VLMs), despite strong benchmark performance, suffer from an implicit yet critical issue: VLMs can shortcut to answers dictated by language prior statistics rather than the actual visual evidence, a phenomenon known as Language Prior Bias that leads to answers that overlook the visual input and undermines the trustworthiness of VLMs. Existing diagnostic methods detect this bias at the benchmark or modality level, but they do not quantify, token by token, how much each input pulls a prediction toward the language prior. We propose LPB, a Shapley-value-based metric that decomposes each VLM prediction into per-token contributions and scores how much it is driven by text rather than the image. To make LPB computation practical, we also introduce Seq2SHAP, an amortized Shapley estimator for autoregressive VLMs, which is 187x faster than KernelSHAP with little loss in accuracy. We show that LPB negatively correlates with correctness on VLind-Bench-LP at the sample level (Spearman rho=-0.568 pooled across nine VLMs) and signals prior-driven errors (AUROC 0.835 pooled across nine VLMs). Beyond diagnosing, our metric is also actionable as a fine-tuning objective (+4.5% average accuracy gain across eight VLMs) and as inference-time guidance to improve VLMs. Together, LPB and Seq2SHAP make language prior bias measurable for every prediction, without labels, a step toward trustworthy VLMs that answer from what they see, not from their language prior.
