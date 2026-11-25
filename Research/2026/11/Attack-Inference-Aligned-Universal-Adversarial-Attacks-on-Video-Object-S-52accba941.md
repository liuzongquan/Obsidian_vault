---
title: "Attack-Inference Aligned Universal Adversarial Attacks on Video Object Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32658"
tags: ["AUV", "视频分割攻击", "通用扰动"]
---

# Attack-Inference Aligned Universal Adversarial Attacks on Video Object Segmentation

提出AUV通用对抗攻击框架，对齐VOS两阶段推理并显著降低分割性能。

[阅读原文](https://arxiv.org/abs/2611.32658)

## 内容

arXiv:2611.32658v1 Announce Type: new
Abstract: Modern video object segmentation (VOS) relies on a two-stage inference paradigm: target initialization and memory-based propagation. However, existing adversarial attacks on VOS often overlook this structure. To bridge this gap, we propose AUV, an adversarial framework that Aligns with the Universal two-stage paradigm of VOS models. Specifically, AUV optimizes a universal adversarial perturbation (UAP) through decoupled training strategies tailored for both initialization and propagation stages. By disrupting the shared memory space, it achieves prompt-agnostic attacks across different modalities, including masks, points, boxes, and language. Extensive experiments show that AUV establishes state-of-the-art VOS attack performance, such as degrading mask-based SAM3 to only 8.4 J&F on DAVIS17-val (compared to 55.4 for the previous SOTA under the same training setup). It also exhibits superior temporal dynamics with the fastest onset, the most enduring persistence, and the support of any-time mid-video attacks. The AUV optimization framework is applicable to different VOS models, revealing vulnerabilities in real-world streaming VOS. Code is available at https://github.com/FudanCVL/AUV.
