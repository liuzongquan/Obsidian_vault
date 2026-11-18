---
title: "Attribution Through the Decoder: Prediction-Space Explanations for Structured Outputs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23161"
tags: ["解码器归因", "Grad-CAM", "旋转预测"]
---

# Attribution Through the Decoder: Prediction-Space Explanations for Structured Outputs

提出经解码器微分的归因方法，避免把仅影响尺度变化的输入误判为重要。

[阅读原文](https://arxiv.org/abs/2611.23161)

## 内容

arXiv:2611.23161v1 Announce Type: cross
Abstract: Networks that predict angles, gaze directions, and rotations do not output these quantities directly: they emit raw coordinates that a fixed decoder, such as normalization, maps to the final prediction. Attribution methods are usually applied to the raw coordinates, so they can credit inputs for changes the decoder discards, such as rescaling a vector when only its direction matters. The resulting explanation can highlight inputs that have no effect on the prediction. We instead attribute through the decoder differential, which for normalization decoders reduces to a scaled tangent projection. We characterize invariance to output rescaling, show that every fixed smooth scalar target on a sphere has points of zero tangential sensitivity, and show that an endpoint-projected variant of Integrated Gradients can still attribute to scale-only inputs, whereas direct angular Integrated Gradients cannot. On synthetic tasks with analytically known relevance, ambient attribution assigns up to 72% of its mass to an irrelevant region. On MPIIGaze validation data, tangent Grad-CAM produces 44% greater prediction displacement under 10% pixel deletion. On PASCAL3D+ with a 6D rotation decoder, the full differential improves mean deletion displacement by 14.1 degrees over the ambient coordinate sum and by 13.8 degrees over a decoder-invariant scalar. Results for a two-polarity tangent LayerCAM variant are mixed: it exceeds ambient-sum LayerCAM on circular regression but no difference is detected on quaternion pose. These results separate two failure sources, radial contamination and scalarization loss. The approach uses existing attribution methods with decoder-aware targets, although some variants also require changes to attribution aggregation. An invariant attribution can still miss inputs that drive the prediction, so invariance and deletion performance should each be checked.
