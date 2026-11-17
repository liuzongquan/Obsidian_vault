---
title: "How Much Does Saliency Accuracy Matter for Saliency-Guided 360-degree Image Compression?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 67
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21532"
tags: ["360度压缩", "显著性预测", "码率节省"]
---

# How Much Does Saliency Accuracy Matter for Saliency-Guided 360-degree Image Compression?

量化显著性精度对360图像压缩增益，轻量预测器即可获得真值上限65%的码率节省，再增加算力收益递减。

[阅读原文](https://arxiv.org/abs/2611.21532)

## 内容

arXiv:2611.21532v1 Announce Type: cross
Abstract: Saliency-guided coding allocates bits to the regions viewers are most likely to attend, but accurate 360-degree saliency prediction is computationally expensive, an obstacle for low-latency immersive streaming applications such as robot teleoperation. We quantify how much saliency-prediction accuracy actually translates into compression gain. Building on a saliency-guided rate-distortion-optimized (RDO) learned codec, modified so that the training-time latent mask is driven by ground-truth saliency, which yields a single, predictor-agnostic codec, we evaluate saliency predictors spanning two orders of magnitude in compute on both the learned codec and H.265/HEVC. The results show that higher saliency-prediction accuracy yields diminishing compression gains: a lightweight predictor fast enough for live use (52 frames per second) captures 65% of the ground-truth oracle's bit-rate saving, a 3.3x heavier one reaches 74%, and a further 38x increase in compute adds no measurable benefit, on either codec. Therefore, lightweight predictors might also be a practical choice for latency-constrained 360-degree streaming.
