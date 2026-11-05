---
title: "The Alpha Blending Hypothesis: Compositing Shortcut in Deepfake Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.10334"
tags: ["深度伪造检测", "Alpha Blending", "BlenD"]
---

# The Alpha Blending Hypothesis: Compositing Shortcut in Deepfake Detection

提出Alpha Blending假设，指出现有检测器实为搜混合痕迹，用仅真实图像加自混合增广实现15个数据集最优平均泛化。

[阅读原文](https://arxiv.org/abs/2605.10334)

## 内容

arXiv:2605.10334v2 Announce Type: replace
Abstract: Recent deepfake detection methods demonstrate improved cross-dataset generalization, yet the underlying mechanisms remain underexplored. We introduce the Alpha Blending Hypothesis, positing that state-of-the-art frame-based detectors primarily function as alpha blending searchers; rather than learning semantic anomalies or specific generative neural fingerprints, they localize low-level compositing artifacts introduced during the integration of manipulated faces into target frames. We experimentally validate the hypothesis, demonstrating that deepfake detectors exhibit high sensitivity to the so-called self-blended images (SBI) and non-generative manipulations. We propose the method BlenD that leverages a large-scale, diverse dataset of real-only facial images augmented with SBI. This approach achieves the best average cross-dataset generalization on 15 compositional deepfake datasets released between 2019 and 2025 without utilizing explicitly generated deepfakes during training. Furthermore, we show that predictions from explicit blending searchers and models resilient to blending shortcuts are highly complementary, yielding a state-of-the-art AUROC of 94.0% in an ensemble configuration. The code with experiments and the trained model will be publicly released.
