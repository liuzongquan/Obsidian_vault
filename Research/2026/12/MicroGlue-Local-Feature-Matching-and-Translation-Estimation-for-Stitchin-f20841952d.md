---
title: "MicroGlue: Local Feature Matching and Translation Estimation for Stitching Materials Micrographs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03910"
tags: ["MicroGlue", "特征匹配", "显微图像拼接"]
---

# MicroGlue: Local Feature Matching and Translation Estimation for Stitching Materials Micrographs

MicroGlue微调LightGlue并用位移分箱估计平移，材料显微图像配准SR@8提升31.17点。

[阅读原文](https://arxiv.org/abs/2612.03910)

## 内容

arXiv:2612.03910v1 Announce Type: new
Abstract: The imaging system limits the field of view of materials micrographs. Stitching neighboring tiles into a wide-field image shows how microstructural features are distributed across a larger area. The stitched image also provides continuous image data for subsequent three-dimensional reconstruction and quantitative microstructural characterization. General-purpose matchers are not adapted to the characteristics of materials micrographs or to tile pairs related primarily by translation. Repetitive textures, weak textures, and photometric differences can lead to incorrect local matches and thus to misaligned tiles. To address this problem, we propose MicroGlue, which combines SuperPoint feature extraction, a LightGlue matcher fine-tuned with supervision, and a displacement-binning procedure to estimate the relative translation between neighboring tiles. We construct image pairs related by translation from general-purpose COCO images and materials micrographs, then augment the training data using dark to introduce photometric degradation and micro to simulate vignetting in microscopy. We estimate relative translation by binning candidate displacements. On a test set of 600 independently acquired pairs of real materials microscopy tiles, MicroGlue improves SR@8 and SR@13 by 31.17 and 31.33 percentage points, respectively, over the original SuperPoint + LightGlue baseline. These results show that MicroGlue outperforms the baseline in translation registration of materials micrographs and provides a viable approach for wide-field microscopy stitching and subsequent analysis.
