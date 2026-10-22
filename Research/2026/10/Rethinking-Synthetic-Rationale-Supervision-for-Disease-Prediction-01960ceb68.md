---
title: "Rethinking Synthetic Rationale Supervision for Disease Prediction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.10279"
tags: ["合成理由监督", "临床预测", "SFT"]
---

# Rethinking Synthetic Rationale Supervision for Disease Prediction

504组对照实验发现先写理由再给标签的SFT持续损害临床预测，且原因不是理由质量不足。

[阅读原文](https://arxiv.org/abs/2606.10279)

## 内容

arXiv:2606.10279v2 Announce Type: replace
Abstract: Supervised fine-tuning with synthetic rationales is widely assumed to improve clinical prediction by teaching models not only what to predict but why. We test this assumption on five-year Alzheimer's disease and related dementias (ADRD) prediction from longitudinal health histories. In this setting, we generate training rationales using the correct labels, then fine-tune models to output a rationale followed by a label. Across a large-scale controlled experiment of 504 configurations, we find that Rationale First SFT consistently and substantially hurts predictive performance relative to Label Only fine-tuning. The degradation persists across model families and data scales, and is not resolved by using a reasoning-oriented base model. A fixed-protocol cardiovascular disease (CVD) validation reproduces similar findings. Crucially, the failure is not explained by poor rationale quality: human expert annotation confirms that the generated rationales are medically accurate and faithfully grounded in patient-specific evidence, and few-shot experiments show that the same rationales improve performance when used as inference-time demonstrations rather than training targets. A simple label-ordering intervention clarifies the mechanism: placing the prediction before the same rationale restores predictive performance. This suggests that conditioning predictions on generated rationales contributes to the degradation. We hope our work paves the way toward a more precise understanding of when and how rationale-based supervision helps and when it does not, guiding the responsible development of language models for high-stakes clinical prediction.
