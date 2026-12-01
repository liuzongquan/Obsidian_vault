---
title: "PIF-3D: Segmentation-Free Point-Image Fusion for Fine-Grained Text-to-3D Retrieval"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40437"
tags: ["PIF-3D", "文本-3D检索", "点-图融合"]
---

# PIF-3D: Segmentation-Free Point-Image Fusion for Fine-Grained Text-to-3D Retrieval

提出PIF-3D，无分割联合点云与多视图图像表示，Text2Shape六项指标均达新SOTA。

[阅读原文](https://arxiv.org/abs/2611.40437)

## 内容

arXiv:2611.40437v1 Announce Type: new
Abstract: Fine-grained text-to-3D retrieval depends on cues distributed across geometry and appearance. Point clouds preserve three-dimensional structure, while rendered views expose complementary visual evidence and strong vision-language priors. Yet independently pooling these modalities prevents them from interacting before retrieval. We introduce \textbf{PIF-3D}, a segmentation-free framework that learns a joint point-image representation using only shape-level correspondences. Its PIF-Joint Transformer (PIF-JT) contextualizes local PointBERT tokens together with pooled multi-view tokens from a locked dino.txt image encoder, then attention-pools them into a unified shape embedding. Low-rank adaptation specializes the dino.txt text branch, and symmetric contrastive learning aligns shapes with captions. PIF-3D requires no part labels, generated captions, or auxiliary 3D--text pretraining. On Text2Shape, it establishes a new state of the art across all six metrics, achieving $32.16\pm1.09$ shape-to-text RR@1 and $18.86\pm0.19$ text-to-shape RR@1. We further use 3DCoMPaT200 to test whether this representation can satisfy multiple localized part-level constraints simultaneously. Under a controlled public-release adaptation, PIF-3D achieves $26.50\pm0.28$ R@1 and $79.75\pm0.52$ R@5 on six-part queries, exceeding the strongest non-PIF baseline by $5.05$ and $7.49$ points. These gains, together with our ablations, show that joint point-image modeling is particularly valuable as queries become more compositional.
