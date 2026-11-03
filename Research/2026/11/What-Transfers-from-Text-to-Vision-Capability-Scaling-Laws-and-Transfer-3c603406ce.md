---
title: "What Transfers from Text to Vision? Capability Scaling Laws and Transfer Dynamics for VLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.00013"
tags: ["VLM", "能力缩放律", "骨干选择"]
---

# What Transfers from Text to Vision? Capability Scaling Laws and Transfer Dynamics for VLMs

提出跨模型族的能力驱动多模态缩放律，用LLM文本能力分数预测VLM表现，基于150+个VLM训练验证。

[阅读原文](https://arxiv.org/abs/2608.00013)

## 内容

arXiv:2608.00013v5 Announce Type: replace-cross
Abstract: Choosing the right large language model (LLM) backbone is the most consequential decision when building a vision-language model (VLM), yet it remains fundamentally unprincipled: compute-based scaling laws fail to generalize across model families, and no framework exists for directly predicting VLM performance before training begins. We propose the Capability-Driven Multimodal Scaling Law, the first cross-family framework that predicts VLM benchmark accuracy from directly observable textual capability. Given a low-dimensional capability score $S$ extracted from LLM textual benchmarks via PCA, we model VLM performance as a function of $S$, with a per-backbone transfer rate and an absorption rate that quantifies data-scaling efficiency. To fit and validate the framework, we train over 150 VLMs on 34 LLMs spanning 7 model families under a strictly controlled recipe. Evaluations on more than 200 textual and 50 multimodal benchmarks show that the law accurately extrapolates transfer rate from models up to 8B parameters to 72B-scale backbones, predicts full VLM training trajectories with high fidelity, and generalizes to entirely held-out model families. Beyond the scaling law, our analysis surfaces actionable insights: certain textual benchmarks negatively correlate with multimodal performance, exposing latent benchmark-gaming behavior; base LLMs outperform instruction-tuned counterparts as VLM backbones due to higher absorption rates and lower data-scaling decay; and different model families occupy distinct positions in the transfer--absorption space. The framework turns backbone selection from costly empirical sweeps into a principled, quantitative decision. Project website: https://wangq-dev.github.io/CDMScaling-Website ; Code: https://github.com/wangq-dev/CDMScaling ; Model weights: https://modelscope.ai/profile/wangq2k
