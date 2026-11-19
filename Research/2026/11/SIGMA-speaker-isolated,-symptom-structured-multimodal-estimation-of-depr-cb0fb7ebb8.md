---
title: "SIGMA: speaker-isolated, symptom-structured multimodal estimation of depression severity from clinical interviews"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23348"
tags: ["SIGMA", "抑郁评估", "多模态"]
---

# SIGMA: speaker-isolated, symptom-structured multimodal estimation of depression severity from clinical interviews

SIGMA通过说话人分离、跨模态注意力和症状结构化联合预测，提升临床访谈抑郁严重度估计。

[阅读原文](https://arxiv.org/abs/2611.23348)

## 内容

arXiv:2611.23348v1 Announce Type: cross
Abstract: Clinical interviews are central to depression assessment but time-consuming and rater-dependent. Automated severity estimation offers scalable screening, yet existing methods often retain interviewer speech (confounding participant cues), fuse modalities late (losing fine-grained cross-modal dynamics), or score symptoms independently (ignoring inter-symptom correlations). We present SIGMA, a speaker-aware, symptom-structured framework for depression-severity estimation from semi-clinical interviews. SIGMA uses speaker diarization to restrict input to participant speech, cross-attention so that text, audio and video condition one another during encoding, and a graded-response head that predicts the eight questionnaire items jointly through a shared latent severity trait with item-specific ordered thresholds. On the Extended Distress Analysis Interview Corpus, SIGMA achieves state-of-the-art performance (CCC 0.762, RMSE 4.13, MAE 3.30 over five seeds). Ablations confirm that isolating participant speech and joint, structured symptom prediction each substantially improve concordance and estimation accuracy.
