---
title: "Beyond Uniform Restoration: Empowering All-in-One Restoration with Pixel-Level Multimodal Guidance"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.09482"
tags: ["MGN-AIR", "图像修复", "像素级提示"]
---

# Beyond Uniform Restoration: Empowering All-in-One Restoration with Pixel-Level Multimodal Guidance

提出像素级多模态引导的全能图像修复框架，按像素区分退化类型与程度。

[阅读原文](https://arxiv.org/abs/2608.09482)

## 内容

arXiv:2608.09482v2 Announce Type: replace-cross
Abstract: All-in-one image restoration is a unified low-level vision task that aims to effectively recover high-quality images from inputs degraded by various types and levels of corruption using a single model. Recent works have achieved remarkable progress by learning degradation-adaptive prompts or network architectures. However, these methods typically apply a uniform restoration strategy across the entire image, neglecting the fact that different regions may suffer from distinct degradation types and varying degrees of severity. In contrast, we propose to perform restoration at the pixel level, thereby enabling more fine-grained and precise control over the restoration process. Specifically, we present MGN-AIR, a novel pixel-level restoration framework for all-in-one image restoration. Our approach first learns to estimate a pixel-level visual prompt. Then, it leverages both textual and visual prompts to provide global and local degradation cues, guiding the model on where to look and how to restore at each pixel. We conduct extensive experiments on multiple all-in-one image restoration benchmarks, covering a wide range of tasks including denoising, deraining, deblurring, dehazing, desnowing, and low-light enhancement. Experimental results demonstrate that our proposed method consistently and significantly outperforms existing approaches.
