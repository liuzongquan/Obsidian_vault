---
title: "FiLM-CAM: Keyed Feature Modulation for Conditional-Access Watermarking"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.30347"
tags: ["FiLM-CAM", "水印", "条件访问"]
---

# FiLM-CAM: Keyed Feature Modulation for Conditional-Access Watermarking

提出FiLM-CAM，用密钥特征调制实现条件访问图像水印与移除。

[阅读原文](https://arxiv.org/abs/2610.30347)

## 内容

arXiv:2610.30347v2 Announce Type: replace
Abstract: We propose FiLM-CAM; a conditional-access image watermarking approach that enforces authorized encoding, decoding, and removal through keyed feature modulation. A secret key conditions a Feature-wise Linear Modulation (FiLM) mechanism that transforms the internal representation of the watermark signal before embedding, thereby coupling the payload to the key at the feature, rather than pixel level. The same key must be presented to condition the decoder to correctly recover the payload embedded in an image. To enforce conditional access, we train the system to maximize the performance gap between authorized and unauthorized use, ensuring reliable extraction under the correct key while inducing failure under incorrect keys. In addition, we design our encoder to estimate the watermark residual invariant to the presence of pre-existing watermarks. This design enables conditional watermark removal via simple re-encoding and subtraction of the residual using iterative refinement, contingent on knowledge of the secret key. We evaluate FiLM-CAM across multiple watermarking encoder-decoder backbones, demonstrating that keyed feature modulation serves as an effective, architecture-agnostic conditional access module (CAM) for image watermarking.
