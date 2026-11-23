---
title: "Serial Dependence Emerges from Optimizing Vision for Noise Robustness"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26949"
tags: ["序列依赖", "去噪鲁棒性", "循环自编码器"]
---

# Serial Dependence Emerges from Optimizing Vision for Noise Robustness

训练循环自编码器重建含噪自然视频，发现序列依赖随噪声增强自发出现，且与人类朝向判断的时间衰减特征吻合。

[阅读原文](https://arxiv.org/abs/2611.26949)

## 内容

arXiv:2611.26949v1 Announce Type: cross
Abstract: Human visual perception is dynamically shaped by the recent past, a phenomenon known as serial dependence. Mechanistic models show that a residual memory trace can generate this dependency, yet its functional purpose (why the visual system should carry information forward in time at all) remains debated. We tested the hypothesis that serial dependence emerges as a normative consequence of optimizing vision for robustness against sensory noise. We trained recurrent autoencoders (a CNN encoder, a ConvGRU memory module, and a CNN decoder) to reconstruct natural videos corrupted by Gaussian noise, with no objective referring to perceptual history. Models that used their temporal memory achieved lower reconstruction error than memory-free counterparts, and this advantage widened as training noise increased, indicating that integrating past context is an adaptive denoising strategy. Probing the trained models with Gabor and dot sequences, we found that memory gave rise to serial dependence spontaneously: an attractive bias toward previous orientations and a spatial "continuity field" toward recently seen locations, both strengthening with training noise. Across temporal delays, the model's serial dependence was strongest for the immediately preceding stimulus and decayed monotonically. This profile quantitatively matched human orientation judgments, including an independent public dataset, once a known response-autocorrelation confound was controlled: an apparent non-monotonicity in one dataset reflected this measurement artifact rather than a genuine model-human mismatch. These findings suggest that serial dependence need not be an idiosyncratic quirk but can arise as a byproduct of optimizing for noise robustness, offering a normative account of perceptual history-dependence that complements existing mechanistic explanations and links behavior to an underlying computational objective.
