---
title: "Reliability-Aware Multimodal Sentiment Prediction Under Local Modality Missingness"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.20543"
tags: ["RM-Net", "多模态情感", "模态缺失"]
---

# Reliability-Aware Multimodal Sentiment Prediction Under Local Modality Missingness

提出可靠性感知网络RM-Net处理局部模态缺失，融合后Macro-F1为0.655。

[阅读原文](https://arxiv.org/abs/2610.20543)

## 内容

arXiv:2610.20543v2 Announce Type: replace
Abstract: Multimodal sentiment models are typically evaluated on complete utterances, yet deployed streams often lose contiguous spans of text, audio, or video. We study such local missingness on aligned CMU-MOSEI features. Our reliability-aware network (RM-Net) preserves original temporal positions, marks unobserved positions with a learned token, outputs bounded per-modality intensity contributions gated by observation quality, and trains with dual-view contiguous-span masking. At inference, we fuse five-seed ensembles of RM-Net and a LoRA-adapted BERT text expert using deterministic weights governed solely by the visible fraction of content tokens. All architecture, checkpoint, and fusion choices are selected and frozen on validation. On the held-out split, the fused predictor achieves a Macro-F1 of 0.655 on clean inputs and 0.634 under 40% mixed missingness; its two-view average exceeds the RM-Net auxiliary-head baseline by 0.024 (95% video-cluster bootstrap CI [0.003, 0.045]). Because this split was inspected during development, these numbers are not a blind test. Exact Shapley attributions across all eight modality subsets and position-level occlusion on the deployed predictor show that removing top-ranked positions lowers predicted-class probability faster than random removal (AUC gap 0.113 on validation). We also document an independent, auditable word-level alignment pipeline for raw clips whose outputs do not feed the predictive models.
