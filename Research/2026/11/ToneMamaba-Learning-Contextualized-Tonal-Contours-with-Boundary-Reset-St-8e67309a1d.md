---
title: "ToneMamaba: Learning Contextualized Tonal Contours with Boundary-Reset State Space Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31267"
tags: ["ToneMamba", "声调识别", "状态空间模型"]
---

# ToneMamaba: Learning Contextualized Tonal Contours with Boundary-Reset State Space Models

提出ToneMamba边界重置状态空间模型，FCU-VOICE-360达97.9%，对话语音提升15.9点。

[阅读原文](https://arxiv.org/abs/2611.31267)

## 内容

arXiv:2611.31267v1 Announce Type: new
Abstract: Mandarin tone recognition in connected speech is challenging because contextual and durational variation reshapes F0 contours. We propose ToneMamba, a boundary-aware state space model that replaces static boundary embeddings with bidirectional state resets at syllable, word, and IPU levels. Fixed weights fuse multi-level representations, while shared-weight bidirectional scans use channel-wise directional fusion to reduce parameters. Dynamic syllable pooling forms tonal contours, and rhythm-conditioned gating incorporates durational information. ToneMamba achieves 97.9% and 74.8% accuracy on FCU-VOICE-360 read and MCDC-8 conversational speech, outperforming the baseline (ToneNet) by 0.9 and 15.9 percentage points, respectively. Ablations show that word-level resets are particularly effective, while rhythm conditioning provides greater gains in conversational speech, underscoring the role of durational variation in spontaneous speech.
