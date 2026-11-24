---
title: "Dual-Branch Gated Fusion for Open-Set Audio Deepfake Source Tracing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.10223"
tags: ["音频深伪溯源", "XLSR-53", "门控融合"]
---

# Dual-Branch Gated Fusion for Open-Set Audio Deepfake Source Tracing

提出双分支门控融合框架溯源音频深伪，MLAAD上ID准确率97.6%、EER 4.9%。

[阅读原文](https://arxiv.org/abs/2606.10223)

## 内容

arXiv:2606.10223v2 Announce Type: replace-cross
Abstract: Attributing a synthetic utterance to its originating system remains an open challenge: closed-set models fail to reject unseen synthesizers and produce overconfident predictions. To address this, we propose a dual-branch gated fusion framework that pairs XLSR-53 with CORES, a 66-dimensional descriptor that, unlike prior Linear Filter Bank (LFB)-only work, spans cepstral, oscillatory, rhythmic, energy, and spectral dimensions to capture complementary synthesis artifacts. Our analysis shows XLSR-53 remains discriminative in-domain (ID) while CORES generalizes stably under distribution shift (OOD), yet their naive concatenation fails due to SSL representational imbalance. To resolve this, an input-conditioned gate adaptively weights each branch under joint training with cross-entropy, an energy margin loss for ID/OOD separation, and a gate diversity term. On the MLAAD benchmark, our system achieves 97.6\% ID accuracy, 4.9\% EERc, and an 83.5\% relative FPR95 reduction over the Interspeech 2025 baseline.
