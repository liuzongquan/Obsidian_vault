---
title: "Uncertainty-Guided Multimodal Consensus for Multimodal Sentiment Analysis"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2510.20256"
tags: ["UMC", "多模态情感", "不确定性"]
---

# Uncertainty-Guided Multimodal Consensus for Multimodal Sentiment Analysis

提出不确定性引导多模态共识UMC，用连续伪标签和可靠性加权融合提升情感分析。

[阅读原文](https://arxiv.org/abs/2510.20256)

## 内容

arXiv:2510.20256v2 Announce Type: replace-cross
Abstract: Multimodal sentiment analysis (MSA) has made considerable progress in recent years. Existing MSA methods mainly learn shared multimodal representations or train unimodal predictors with a common multimodal label. However, assigning the shared label to every modality can obscure modality-specific sentiment, while direct fusion may overemphasize unreliable predictions when modalities disagree. To address these issues, we propose Uncertainty-Guided Multimodal Consensus (UMC), which first recovers continuous unimodal pseudo-labels and then forms a reliability-aware consensus across modalities. Our method consists of two key components: i) Continuous Prototype-Guided Label Recovery (CPLR), which combines heteroscedastic predictions with ordered sentiment prototypes and uses confidence and label conflict to refine continuous unimodal pseudo-labels, and ii) Reliability and Precision Consensus (RPC), which estimates sample-dependent modality reliability from predictive statistics and cross-modal disagreement and combines it with predictive precision through a closed-form consensus solver. Extensive experiments conducted on four publicly available MSA datasets demonstrate the effectiveness and superiority of our proposed model.
