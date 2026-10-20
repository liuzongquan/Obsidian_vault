---
title: "CrossPortrait: Cross-Species Portrait Animation via Adversarial Motion Alignment"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17532"
tags: ["CrossPortrait", "跨物种动画", "对抗域适应"]
---

# CrossPortrait: Cross-Species Portrait Animation via Adversarial Motion Alignment

提出CrossPortrait，用物种路由表情编码器与表情级对抗域适应抑制驱动物种泄漏，实现人-动物、动物-人及跨物种动画。

[阅读原文](https://arxiv.org/abs/2610.17532)

## 内容

arXiv:2610.17532v2 Announce Type: replace
Abstract: Cross-species portrait animation, which aims to animate a source portrait of species A using a driving video of species B, is particularly challenging due to substantial anatomical differences in facial structures across species. Previous works typically fine-tune human portrait animation models on animal video datasets but often suffer from driving-species leakage. To address this, we propose CrossPortrait, a novel framework for expressive cross-species portrait animation, supporting diverse scenarios including human-to-animal, animal-to-human and cross-species animal-to-animal (e.g. cat-to-dog) animation. Specifically, we decompose the portrait motion into rigid head poses and expression keypoints. To accommodate species-specific facial structures while facilitating cross-species expression alignment, we introduce a species-routed expression encoder that incorporates species-specific LoRAs into a unified expression encoder. Furthermore, we introduce expression-level adversarial domain adaptation (Ex-ADA) to suppress driving-species-specific information in the expression latents, thereby mitigating species leakage and promoting a shared expression space across species. Extensive experiments show that our method enables expressive and identity-preserving portrait animation across diverse species and outperforms other state-of-the-art approaches.
