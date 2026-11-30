---
title: "FCEdit: Frequency-Calibrated Endpoint Correction for Source-Consistent Inversion-Free Flow Editing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37258"
tags: ["FCEdit", "流编辑", "频率校准"]
---

# FCEdit: Frequency-Calibrated Endpoint Correction for Source-Consistent Inversion-Free Flow Editing

提出FCEdit免反演流编辑框架，在时间和频率上校准端点修正，提升源图像一致性。

[阅读原文](https://arxiv.org/abs/2611.37258)

## 内容

arXiv:2611.37258v1 Announce Type: new
Abstract: Inversion-free text-guided image editing with pretrained rectified-flow models modifies real images without costly inversion or image-specific optimization. However, errors accumulated along the sampling trajectory cause preserved content to drift from the original image. Existing remedies mitigate this drift with a constant or time-scheduled scalar correction, treating every frequency component as equally reliable, which locks editing into a rigid trade-off between source fidelity and editability. We propose FCEdit, an inversion-free editing framework that calibrates this endpoint correction across time and frequency. A closed-form Wiener gain, built from a spectral prior on the latent and an uncertainty model of the learned flow, determines how far each frequency component of the correction should be trusted. This gain recovers prior scalar schedules as frequency-flat special cases. An energy-guided soft decomposition further allocates editing and correction signals without external masks or extra network evaluations. On PIE-Bench, FCEdit substantially improves source consistency while maintaining competitive editability, reducing background LPIPS by 12% relative to the strongest baseline. It is also the most preferred method in a human study.
