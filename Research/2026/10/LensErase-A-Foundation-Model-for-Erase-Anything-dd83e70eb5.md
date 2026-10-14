---
title: "LensErase: A Foundation Model for Erase Anything"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18072"
tags: ["LensErase", "擦除基础模型", "1亿数据"]
---

# LensErase: A Foundation Model for Erase Anything

发布通用擦除基础模型LensErase，构建1.01亿样本数据集并支持文字与多物体擦除。

[阅读原文](https://arxiv.org/abs/2610.18072)

## 内容

arXiv:2610.18072v1 Announce Type: new
Abstract: We introduce LensErase, a general-purpose mask-based Erase Anything foundation model designed to cover a broad spectrum of real-world erase scenarios. LensErase supports diverse objects, visual text, watermarks, associated visual effects, multiple-object removal, and a wide range of object scales, aspect ratios, and image resolutions. First, to enable such broad coverage, we construct LensErase-100M, a large-scale dataset containing 101.07 million paired source-mask-target examples spanning diverse erase scenarios. Second, we pretrain LensErase from the text-to-image model Lens, adapting its strong generative prior to mask-based erasing. To efficiently incorporate the source image and erase mask, we propose Mask-Aware RoPE, a 3D rotary positional encoding that directly injects mask information into the source-image tokens without introducing a separate mask token sequence. Finally, we refine the model through supervised fine-tuning and reinforcement learning with contract-guided, region-aware rewards, and apply TraceFusion at inference to preserve high-fidelity content outside the effective edit region. Across six public benchmarks and the proposed LensErase-Bench, LensErase achieves substantial improvements under both reference-based objective metrics and reference-free VLM evaluation. We hope LensErase can serve as a foundational model for erase-related applications and systems.
