---
title: "MOSAIC: Learning Object-Centric Structural Representations for Remote Sensing Image Super-Resolution"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.13547"
tags: ["MOSAIC", "遥感超分", "结构先验"]
---

# MOSAIC: Learning Object-Centric Structural Representations for Remote Sensing Image Super-Resolution

提出MOSAIC面向遥感图像超分，提取目标级结构槽与原型记忆，×4设定PSNR较DiT4SR最多提升4.54dB。

[阅读原文](https://arxiv.org/abs/2610.13547)

## 内容

arXiv:2610.13547v2 Announce Type: replace
Abstract: Remote sensing image super-resolution (RSISR) requires faithfully reconstructing small foreground objects, multi-scale structures, and repetitive spatial patterns from degraded observations. Despite recent advances in generative super-resolution, existing methods often rely on dense low-resolution (LR) conditioning, which can entangle salient foreground structures with dominant backgrounds and insufficiently exploit complementary structural evidence across scales and samples. To address these limitations, we propose MOSAIC, an object-centric structural representation learning framework that complements dense spatial conditioning with compact structural guidance for generative RSISR. Specifically, MOSAIC extracts object-centric structural slots to emphasize salient foreground evidence, adaptively integrates stable cross-scale structures with fine-grained details to address substantial scale variation, and exploits recurring spatial patterns through image-guided retrieval from a shared prototype memory. The resulting representations combine image-specific evidence with shared structural priors to provide scene-level guidance for faithful reconstruction. Extensive experiments on UCMerced, AID, and RSSCN7 demonstrate consistent PSNR improvements across $\times 2$ and $\times 4$ settings, with gains of 2.07, 4.54, and 1.49 dB over DiT4SR at $\times 4$, respectively, alongside favorable LPIPS results and improved structural preservation. The code will be publicly released.
