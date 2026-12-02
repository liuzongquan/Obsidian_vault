---
title: "LiSC: Lesion-Size-Stratified Compression Analysis Shows Small Lesions Vanish While Dice Stays Flat in White Matter Hyperintensity Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01194"
tags: ["模型压缩", "WMH分割", "病灶召回"]
---

# LiSC: Lesion-Size-Stratified Compression Analysis Shows Small Lesions Vanish While Dice Stays Flat in White Matter Hyperintensity Segmentation

对白质高信号分割做按病灶尺寸分层的压缩分析，发现Dice仅降0.016但小病灶召回下降0.197。

[阅读原文](https://arxiv.org/abs/2612.01194)

## 内容

arXiv:2612.01194v1 Announce Type: cross
Abstract: Deploying white matter hyperintensity (WMH) segmentation on machines without GPUs motivates model compression. When a 1.98 M-parameter U-Net is reduced to 0.12 M parameters, the Dice similarity coefficient (DSC) falls by only 0.016, but small-lesion recall falls by 0.197, showing that DSC hides a much larger loss. We compare four compression families and an attention variant at a matched parameter budget using lesion-size-stratified recall. Removing the deepest U-Net stage gives the highest small-lesion recall (0.479) of the compression families, not significantly different from a four-times-larger model, with DSC close to the uncompressed baseline. This gain costs 3.4 times the MACs of uniform width scaling; at matched compute (and one quarter of the parameters), the recall gain is offset by lower lesion precision. Compression studies for WMH segmentation should therefore report lesion-size-stratified recall alongside DSC.
