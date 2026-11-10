---
title: "BiRefNet-V2: Rethinking Bilateral Reference for High-Resolution Dichotomous Image Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 85
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11272"
tags: ["BiRefNet-V2", "二分图像分割", "DINOv3"]
---

# BiRefNet-V2: Rethinking Bilateral Reference for High-Resolution Dichotomous Image Segmentation

提出BiRefNet-V2双边参考分割框架，在DIS5K等13个评测集取得最优，训练轮次降至50。

[阅读原文](https://arxiv.org/abs/2611.11272)

## 内容

arXiv:2611.11272v1 Announce Type: new
Abstract: Dichotomous image segmentation requires pixel-accurate foreground-background separation while preserving fine structures such as thin filaments, sharp edges, and intricate textures. BiRefNet addressed this challenge through bilateral references, combining image patches and gradient information, but its inward reference loses local spatial structure and lacks semantic guidance, while its outward reference relies on single-channel gradient attention. We recast this paradigm as controlled information recovery - locality determines what spatial information survives, semantic selectivity what information enters, and focused boundary supervision where refinement occurs - and propose BiRefNet-V2 to implement it: (1) locality-preserving and semantically guided detail injection through space-to-depth transformation, overlapping patches, and a Semantically Guided Gate; (2) a learned boundary stream with focused supervision that generates full-channel residual attention without requiring boundary annotations; and (3) a dual-branch decoder integrating depth-wise boundary convolutions with large-kernel attention. A modernized framework - LayerNorm, GELU, the Lion optimizer, and a DINOv3 backbone - cuts training from 600 to 50 epochs. Extensive experiments demonstrate state-of-the-art performance on DIS5K, camouflaged object detection, and high-resolution salient object detection across all 13 evaluation sets. Code is available at https://github.com/ZhengPeng7/BiRefNet-V2.
