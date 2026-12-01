---
title: "Borrowing Shapes Across Instruments: Synthetic Training Images for Solar Filament Instance Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38633"
tags: ["太阳暗条", "实例分割", "合成数据"]
---

# Borrowing Shapes Across Instruments: Synthetic Training Images for Solar Filament Instance Segmentation

研究用跨仪器形状迁移构造训练图像，YOLO加U-Net流程PQ由0.4719提升至0.4819。

[阅读原文](https://arxiv.org/abs/2611.38633)

## 内容

arXiv:2611.38633v1 Announce Type: new
Abstract: Solar filament masks from different instruments encode useful shape information, but image contrast and annotation conventions vary. We study two ways to construct training images for full-disk GONG H-alpha instance segmentation. The first transfers annotated GONG filament cutouts and their masks onto a GONG background. The second transfers filament outlines from CHASE and renders their contrast using attenuation profiles measured from GONG training observations. In early YOLO experiments, internal validation panoptic quality (PQ) was 0.39 with real GONG images alone and 0.43 with GONG copy-paste. We evaluated subsequent configurations on 91 GONG development frames with 101 annotator-image groups and 708 reference instances. At identical decoding settings, a ConvNeXt-Tiny U-Net trained with CHASE-shape composites obtained 0.431117 PQ compared with 0.429419 for GONG copy-paste. It produced 6.65% fewer false positives and 3.04% more false negatives, with nearly unchanged mean IoU among matched masks. Selecting a separate decoding threshold gave 0.431339 PQ. In a separate experiment, continuing both branches of a GONG ensemble on CHASE observations alone reduced GONG PQ from 0.471930 to 0.106709 under the original fusion rules. The full YOLO + U-Net pipeline trained with real GONG images and both synthetic sources achieved 0.4819 PQ compared with 0.4719 for the original ensemble on the same 91 frames. Differences in sampling, optimization history, decoding, and execution environment limit attribution of the observed gains to synthesis alone.
