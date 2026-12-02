---
title: "Self-Supervised Network-Guided Physical Candidate Inference for Reduced-Band LWIR Material Identification and Texture Recovery"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01983"
tags: ["SS-NPCI", "LWIR高光谱", "材质识别"]
---

# Self-Supervised Network-Guided Physical Candidate Inference for Reduced-Band LWIR Material Identification and Texture Recovery

提出自监督网络引导的物理候选推断方法，解决少波段LWIR下材质与温度解耦的歧义。

[阅读原文](https://arxiv.org/abs/2612.01983)

## 内容

arXiv:2612.01983v1 Announce Type: new
Abstract: Long-wave infrared (LWIR) hyperspectral radiance decomposition supports joint material identification, temperature estimation, and thermal-illumination texture recovery. Under reduced spectral bands, adjustments to temperature and the thermal lighting factor can partly compensate for emissivity differences, allowing distinct material-parameter combinations to produce nearly indistinguishable radiance fits. To resolve this physical-equivalence ambiguity, we propose Self-Supervised Network-Guided Physical Candidate Inference (SS-NPCI). Specifically, self-supervised initialization networks predict per-pixel temperature search centers and spatial material probabilities from physical radiance cues without ground-truth component labels. Anchored by these predictions, joint physical candidates bind each material to its grid-selected temperature and closed-form estimate of the thermal lighting factor, and residual-gated sequential multi-scale spatial scoring disambiguates competing candidates within a fixed retained pool. Finally, exploiting smoother intra-material temperature variation, a spatially smoothed auxiliary temperature guides closed-form re-estimation of the thermal lighting factor under the selected material emissivity without altering the selected labels or temperatures. At 49 bands on a real LWIR observation, fixed-pool spatial disambiguation raises conditional selection accuracy on retained-reference pixels from 57.20% to 89.67%, with 88.07% overall accuracy. Across six band configurations from 49 down to 4 bands, SS-NPCI achieves the highest average material accuracy and interior texture recovery (Edge F1 and SSIM) in every configuration, maintains sub-0.21 K temperature MAE, and runs one to two orders of magnitude faster than physical optimization.
