---
title: "DAWN: Regression and Flow Matching on LoRA-Tuned DINOv3 for Thermal-to-Visible Drone Imagery"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40261"
tags: ["DAWN", "热红外转可见光", "DINOv3"]
---

# DAWN: Regression and Flow Matching on LoRA-Tuned DINOv3 for Thermal-to-Visible Drone Imagery

提出DAWN，用LoRA调优DINOv3单次预测热红外到可见光图像，回归版20.48dB且每帧11ms。

[阅读原文](https://arxiv.org/abs/2611.40261)

## 内容

arXiv:2611.40261v1 Announce Type: new
Abstract: In daytime thermal-to-visible drone imagery, lightness within a local region is largely a function of thermal intensity, whereas colour is ambiguous. Based on this structure, DAWN represents lightness as an affine bilateral grid over thermal intensity alongside a low-resolution chroma map, and predicts both in a single pass of a 7.8M-parameter transformer of six DiT blocks conditioned on a LoRA-tuned DINOv3 encoder. On 781 held-out box-aligned DroneVehicle test pairs, fitting the lightness grid directly to the photographs reaches 24.45 dB $L^\ast$ PSNR, an approximate ceiling for this representation. Training the same network by direct regression (DAWN) and by conditional flow matching (DAWN-Flow), and comparing both with pix2pix on the same pairs, separates accuracy, realism and uncertainty. Single-pass regression (DAWN) is the most accurate, reaching 20.48 dB and a CIEDE2000 of 7.84 (mean of three seeds) in 11.02 ms per frame on an RTX 5090. On the same pairs, pix2pix produces sharper, more colourful images at the cost of higher distortion (18.56 dB, 10.92 CIEDE2000). Trained with conditional flow matching (DAWN-Flow, 20.01 dB with two Euler steps), the same architecture yields per-pixel sample-spread uncertainty whose mean per image ranks test frames by $L^\ast$ error (Spearman $\rho=0.77$) but underestimates it about fivefold. Replacing the tuned DINOv3 encoder with a small CNN costs 0.61 dB and keeping DINOv3 frozen costs 0.24 dB, while its gated attention prior, the training schedule, the token-loss weighting and guided chroma upsampling bring no measurable gain.
