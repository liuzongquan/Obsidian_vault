---
title: "ORBIT: Offset-based Activation Steering for Cross-lingual Multimodal Fact Verification"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27421"
tags: ["ORBIT", "多模态核查", "低资源语言"]
---

# ORBIT: Offset-based Activation Steering for Cross-lingual Multimodal Fact Verification

用推理时偏移向量干预ORBIT，缓解小模型在低资源语言多模态事实核查的精度崩塌。

[阅读原文](https://arxiv.org/abs/2611.27421)

## 内容

arXiv:2611.27421v1 Announce Type: new
Abstract: Multimodal fact verification faces a fundamental accessibility bottleneck: while large proprietary models exhibit cross-lingual robustness, small vision-language models suffer a severe, disproportionate accuracy collapse on low-resource languages. Closing this gap traditionally requires prohibitive scale or extensive language-specific fine-tuning. In this work, we propose Offset Recovery via Bilingual Inference-time Technique (ORBIT), an algorithmic intervention that mitigates this collapse at inference time. ORBIT estimates span-specific offset vectors from parallel claim-evidence instances and applies them to claim and evidence representations, targeting the cross-lingual degradation induced by low-resource evidence. Experiments across 81 configurations reveal that ORBIT substantially recovers both accuracy and F1-score in low-resource settings, exposes calibration offset norms as a diagnostic proxy, and outperforms translation-based and steering baselines.
