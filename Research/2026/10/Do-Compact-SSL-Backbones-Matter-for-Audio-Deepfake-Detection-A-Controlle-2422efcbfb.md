---
title: "Do Compact SSL Backbones Matter for Audio Deepfake Detection? A Controlled Study with RAPTOR"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 71
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.06164"
tags: ["RAPTOR", "音频深伪检测", "HuBERT"]
---

# Do Compact SSL Backbones Matter for Audio Deepfake Detection? A Controlled Study with RAPTOR

受控比较紧凑SSL骨干，发现多语言HuBERT预训练轨迹而非模型规模决定跨域深伪检测鲁棒性。

[阅读原文](https://arxiv.org/abs/2603.06164)

## 内容

arXiv:2603.06164v2 Announce Type: replace-cross
Abstract: Self-supervised learning (SSL) underpins modern audio deepfake detection, yet most prior work centers on a single large wav2vec2-XLSR backbone, leaving compact under studied. We present RAPTOR, Representation Aware Pairwise-gated Transformer for Out-of-domain Recognition a controlled study of compact SSL backbones from the HuBERT and WavLM within a unified pairwise-gated fusion detector, evaluated across 14 cross-domain benchmarks. We show that multilingual HuBERT pre-training is the primary driver of cross-domain robustness, enabling 100M models to match larger and commercial systems. Beyond EER, we introduce a test-time augmentation protocol with perturbation-based aleatoric uncertainty to expose calibration differences invisible to standard metrics: WavLM variants exhibit overconfident miscalibration under perturbation, whereas iterative mHuBERT remains stable. These findings indicate that SSL pre-training trajectory, not model scale, drives reliable audio deepfake detection.
