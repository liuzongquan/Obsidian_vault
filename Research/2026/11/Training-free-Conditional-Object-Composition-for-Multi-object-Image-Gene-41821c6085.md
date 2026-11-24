---
title: "Training-free Conditional Object Composition for Multi-object Image Generation with Diffusion Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00804"
tags: ["多物体生成", "组合生成", "免训练"]
---

# Training-free Conditional Object Composition for Multi-object Image Generation with Diffusion Models

提出免训练条件物体组合框架，先生成N-1个物体再以修补形式组合剩余物体并加布局引导。

[阅读原文](https://arxiv.org/abs/2611.00804)

## 内容

arXiv:2611.00804v2 Announce Type: replace
Abstract: Multi-object image generation in text-to-image diffusion models remains challenging, as existing approaches struggle to reliably generate all objects specified in a prompt. Compositional approaches that generate objects independently often fail to capture the interactions among them, whereas joint generation methods tend to suffer from inter-object interference. In this work, we propose a training-free framework, termed conditional object composition, that relaxes joint generation methods by taking one step back toward compositional approaches. Our framework decomposes the generation of $N$ objects into two stages: it first generates a subset of $N-1$ objects and then composes the remaining object conditioned on the generated content. To enable effective composition, we adopt an inpainting-based formulation with layout guidance to preserve existing regions and encourage spatially coherent placement. To address the challenge of selecting which objects to generate separately, we introduce an attention-based scoring mechanism based on cross-attention maps and further explore the use of off-the-shelf object detectors. We evaluate our method on multi-object image generation using the widely adopted MS COCO dataset. Experimental results show that our approach achieves competitive or improved performance compared to existing methods, particularly as the number of objects increases. Further studies highlight the importance of the proposed design choices. The source code is available at https://github.com/ShampooWang/condComp\_imageGen/tree/main
