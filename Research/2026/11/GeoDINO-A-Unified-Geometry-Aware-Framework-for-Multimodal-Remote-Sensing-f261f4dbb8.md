---
title: "GeoDINO: A Unified Geometry-Aware Framework for Multimodal Remote Sensing Semantic Segmentation Across Domains"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36058"
tags: ["GeoDINO", "遥感分割", "跨域泛化"]
---

# GeoDINO: A Unified Geometry-Aware Framework for Multimodal Remote Sensing Semantic Segmentation Across Domains

GeoDINO用DSM几何引导冻结DINOv3并做参数高效微调，提升遥感语义分割域内与跨域mIoU。

[阅读原文](https://arxiv.org/abs/2611.36058)

## 内容

arXiv:2611.36058v1 Announce Type: new
Abstract: Optical imagery and digital surface models (DSMs) provide complementary appearance and geometric cues for remote sensing semantic segmentation. In practice, pixel-wise labels are costly and cover only a few regions, so segmentation trained on labeled regions has to be accurate both on these regions and on new regions without labels. However, existing multimodal segmentation methods, including recent foundation-model-based ones, focus mainly on in-domain accuracy and pay less attention to generalization across domains, whereas domain generalization (DG) methods target cross-domain generalization but are designed mainly for single-modal optical imagery. To this end, we propose GeoDINO, a unified geometry-aware and parameter-efficient framework that learns from a single labeled source domain and remains accurate both in-domain and on unseen target domains. GeoDINO uses DSM geometry to guide a frozen DINOv3 encoder: GeoPrior derives pairwise structural relations from the DSM, and geometry-aware low-rank adaptation (GeoLoRA) injects them as an attention bias into the optical branch during parameter-efficient fine-tuning (PEFT). A deformable sparse cross-attention (DeSCA) module then selects which cross-modal interactions are fused, and a multimodal masked image modeling (mmMIM) objective with random single-modality masking trains the model under incomplete observations. On five in-domain tasks on ISPRS Vaihingen, ISPRS Potsdam, and MMHunan, GeoDINO improves mean intersection over union (mIoU) by 1.20% on average over existing single-modal and multimodal segmentation methods. On eight cross-domain tasks covering region shift, spectral shift, and their combination, it improves mIoU by 1.23% on average over source-only domain-adaptation architectures, single-modal remote sensing DG models, and same-framework PEFT variants.
