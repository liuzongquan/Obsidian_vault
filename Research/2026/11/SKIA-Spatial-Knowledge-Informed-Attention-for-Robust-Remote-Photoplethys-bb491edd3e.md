---
title: "SKIA: Spatial-Knowledge Informed Attention for Robust Remote Photoplethysmography under Lower-Face Motion Artifacts"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 69
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29330"
tags: ["SKIA", "rPPG", "面部运动抑制"]
---

# SKIA: Spatial-Knowledge Informed Attention for Robust Remote Photoplethysmography under Lower-Face Motion Artifacts

提出遮挡下半脸的轻量rPPG框架SKIA，UBFC-rPPG上波形相关0.7522、心率MAE 3.73bpm。

[阅读原文](https://arxiv.org/abs/2611.29330)

## 内容

arXiv:2611.29330v1 Announce Type: new
Abstract: Remote photoplethysmography (rPPG) enables contactless physiological monitoring from facial videos, but facial motion, particularly mouth and jaw movements during cognitive and communicative tasks, can severely degrade signal reconstruction. We present SKIA, a lightweight, mask-guided framework that suppresses motion-prone lower-face regions while preserving physiological cues from the forehead and cheeks. Using the UBFC-rPPG benchmark, we first investigate static lower-face suppression in the classical CHROM pipeline. Static masking improves waveform Pearson correlation from 0.3507 to 0.4166 (p < 0.001) and reduces heart-rate mean absolute error (MAE) from 33.50 to 23.44 bpm. Building on this finding, we introduce SKIA-Net, a compact spatiotemporal architecture that combines raw facial frames, statically masked representations, and temporal motion differences to reconstruct blood volume pulse (BVP) waveforms. The full model achieves a Pearson correlation of 0.7522 and a heart-rate MAE of 3.73 bpm on UBFC-rPPG, outperforming single-stream variants. Ablation studies show that the static mask provides complementary information to raw appearance and that static anatomical priors outperform the tested dynamic optical-flow-based masking strategy. These results suggest that spatially informed, temporally stable masking can improve motion-robust rPPG estimation. Code: https://github.com/lee-vtruong/SKIA-rPPG
