---
title: "Detecting Temporal Concepts in Video Transformers via a No-False-Positives Test"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33353"
tags: ["NFP检验", "视频Transformer", "时序特征"]
---

# Detecting Temporal Concepts in Video Transformers via a No-False-Positives Test

提出具统计特异性保证的No-False-Positives检验识别视频模型中编码时序概念的表示，在VideoMAE、V-JEPA2与TimeSformer中均检出时序特征而DINOv2未检出。

[阅读原文](https://arxiv.org/abs/2610.33353)

## 内容

arXiv:2610.33353v1 Announce Type: new
Abstract: Video models have the architecture to support encoding temporal aspects of the input, i.e. concepts that require more than one frame to define, like object movement. However, because motion and appearance change are entangled, a feature that appears to encode temporal concepts like object movement may instead encode non-temporal concepts like spatial presence at different positions whose activations merely correlate with motion. To resolve this, we introduce the No-False-Positives (NFP) test, a statistical test with a formal guarantee of statistical specificity for identifying features encoding temporal concepts. Using specially designed stimuli, we apply this test to representations produced by VideoMAE, V-JEPA2, and TimeSformer, and observe that temporal features exist in each model. We validate the test first by showing it yields no temporal features for the DINOv2 image-encoder. Then, using a synthetic representation space, we show that detection rate increases with a direction's projection onto the temporal subspace, and that Sparse Autoencoder features test-flagged as temporal project much more of their norm onto the temporal subspace than unflagged features. Interventions on temporal SAE features yield mixed results across models, suggesting that intervening on temporal features may not outperform a non-temporal feature baseline.
