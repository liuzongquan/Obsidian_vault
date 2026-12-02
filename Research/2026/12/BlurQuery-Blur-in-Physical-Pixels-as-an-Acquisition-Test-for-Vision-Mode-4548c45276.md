---
title: "BlurQuery: Blur in Physical Pixels as an Acquisition Test for Vision Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00451"
tags: ["BlurQuery", "模糊估计", "病理图像"]
---

# BlurQuery: Blur in Physical Pixels as an Acquisition Test for Vision Models

BlurQuery零样本预测物理像素级模糊图，阈值可跨染色与设备迁移，并能预测视觉基础模型特征开始漂移的时机。

[阅读原文](https://arxiv.org/abs/2612.00451)

## 内容

arXiv:2612.00451v1 Announce Type: new
Abstract: Two questions can determine whether an acquired image is suitable for a vision model: how much blur can the model tolerate, and was every region captured within that tolerance? Existing tools answer neither. Blur detectors produce binary masks, focus measures yield content-dependent unitless scores, and dedicated defocus estimators remain inaccurate. We present BlurQuery, a zero-shot, reference-free method that predicts a dense blur map in physical pixels from a single image. BlurQuery outperforms a dedicated defocus estimator on RTF (MAE 0.050 vs.\ 0.077), while a single blur threshold transfers across 441 SlideInspect whole-slide images and stains, achieving per-slide Dice 0.644 versus 0.425 for the best released pathology tool. On multi-plane fluorescence z-stacks, BlurQuery also predicts when a pathology foundation model's features begin to drift (AUC 0.85 vs.\ $\leq$ 0.602 for other focus measures, over 16 slides). Because BlurQuery reports blur in a consistent physical unit, a model's tolerance to blur can be measured once and applied to any acquisition. This converts a blur map into a credibility map that shows where predictions such as P(cancer) can be trusted, where they become unreliable, and which regions should be re-acquired. The result extends beyond microscopy. On real optical defocus in natural photographs, BlurQuery predicts feature drift across five vision models better than classical focus measures. We also release a new training dataset containing more than 10,000 motion-blur clips captured at 2.7K and 240 fps, with ABME interpolation used to synthesize realistic exposure-integrated blur and SEA-RAFT optical flow providing dense pixel-level supervision.
