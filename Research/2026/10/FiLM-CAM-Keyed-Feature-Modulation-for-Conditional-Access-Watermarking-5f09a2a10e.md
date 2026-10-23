---
title: "FiLM-CAM: Keyed Feature Modulation for Conditional-Access Watermarking"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30347"
tags: ["FiLM-CAM", "水印", "密钥调制"]
---

# FiLM-CAM: Keyed Feature Modulation for Conditional-Access Watermarking

用密钥条件化FiLM调制水印特征，实现授权编解码与可控移除的图像水印。

[阅读原文](https://arxiv.org/abs/2610.30347)

## 内容

arXiv:2610.30347v1 Announce Type: new
Abstract: We propose FiLM-CAM; a conditional-access image watermarking approach that enforces authorized encoding, decoding, and removal through keyed feature modulation. A secret key conditions a Feature-wise Linear Modulation (FiLM) mechanism that transforms the internal representation of the watermark signal before embedding, thereby coupling the payload to the key at the feature, rather than pixel level. The same key must be presented to condition the decoder to correctly recover the payload embedded in an image. To enforce conditional access, we train the system to maximize the performance gap between authorized and unauthorized use, ensuring reliable extraction under the correct key while inducing failure under incorrect keys. In addition, we design our encoder to estimate the watermark residual invariant to the presence of pre-existing watermarks. This design enables conditional watermark removal via simple re-encoding and subtraction of the residual using iterative refinement, contingent on knowledge of the secret key. We evaluate FiLM-CAM across multiple watermarking encoder-decoder backbones, demonstrating that keyed feature modulation serves as an effective, architecture-agnostic conditional access module (CAM) for image watermarking.
