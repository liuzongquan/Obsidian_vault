---
title: "From Pairwise to Collective: Encoder Collections Make Unpaired Vision-Language Alignment Reliable"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28753"
tags: ["ConsensusAlign", "无配对对齐", "视觉文本编码器"]
---

# From Pairwise to Collective: Encoder Collections Make Unpaired Vision-Language Alignment Reliable

提出ConsensusAlign，用编码器集合的模态内对应做池化后拟合单一跨模态桥接，平均对齐误差从0.1457降至0.0099。

[阅读原文](https://arxiv.org/abs/2611.28753)

## 内容

arXiv:2611.28753v1 Announce Type: new
Abstract: Strong vision and text encoders can be trained independently, but their representations are not directly comparable. Connecting them usually requires paired image-text data, which may be unavailable. Unpaired alignment instead fits a map between a vision and a text encoder from feature-space geometry alone, enabling text-based retrieval and zero-shot classification without paired data. Treating each pair independently leads to fragile searches, repeated fitting, and uncertain map quality. A collection of encoders supplies additional supervision: all vision encoders embed the same images and all text encoders the same texts. Correspondences within each modality are therefore known exactly, while the cross-modal correspondence remains hidden. ConsensusAlign pools each modality into a shared space, fits one unpaired cross-modal bridge, and transfers it in closed form to every encoder pair. New encoders join through same-modality fitting without repeating the cross-modal search. On 21 vision-text encoder pairs and five seeds, pooled fitting aligns every pair, whereas pairwise fits fail in 68 of 105 pair-seed cells. Mean alignment error (FOSCTTM) falls from 0.1457 to 0.0099, and zero-shot accuracy nearly doubles on ten datasets. Gains persist across the tested within-modality pooling constructions with a WP bridge. New corpora reuse the bridge through native maps fitted to unlabeled target features from every source encoder. Agreement with separately fitted reference maps detects failures on COCO.
