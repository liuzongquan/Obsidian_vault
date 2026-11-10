---
title: "RefRef: A Dataset and Benchmark for Reconstructing Refractive and Reflective Objects"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.05848"
tags: ["RefRef", "折射反射", "3D重建"]
---

# RefRef: A Dataset and Benchmark for Reconstructing Refractive and Reflective Objects

发布RefRef数据集，含150合成与60真实折射反射场景，并提供oracle与两阶段基线推进该重建任务。

[阅读原文](https://arxiv.org/abs/2505.05848)

## 内容

arXiv:2505.05848v4 Announce Type: replace
Abstract: Modern 3D reconstruction and novel view synthesis approaches have demonstrated strong performance on scenes with opaque, non-refractive objects. However, most assume straight light paths and therefore cannot properly handle refractive and reflective materials. The lack of datasets specialized for these effects has impeded efforts to fairly and thoroughly evaluate performance and thereby make progress in this domain. Most existing datasets focus on opaque scenes, while those targeting refractive objects are often limited to thin glass with negligible ray bending, untinted single-material objects, or backgrounds treated as infinitely-distant, leaving key failure modes under strong refraction untested. To address this gap, we introduce the RefRef dataset. It contains 150 synthetic and 60 real scenes spanning varying levels of geometric complexity and diverse background types that expose the limitations of existing methods. For the purpose of benchmarking, we also provide an oracle method that, given the object geometry and refractive indices, calculates accurate light paths for neural rendering, and a simple two-stage baseline that relaxes these assumptions. We evaluate these against state-of-the-art methods and show that the task is far from solved.
