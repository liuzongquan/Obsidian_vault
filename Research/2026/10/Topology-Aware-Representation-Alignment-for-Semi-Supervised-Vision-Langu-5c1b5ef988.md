---
title: "Topology-Aware Representation Alignment for Semi-Supervised Vision-Language Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.26370"
tags: ["ToMA", "持续同调", "视觉语言对齐"]
---

# Topology-Aware Representation Alignment for Semi-Supervised Vision-Language Learning

论文提出ToMA，利用持续同调分解跨模态关系并对齐视觉语言表示，在遥感与时尚检索等半监督任务上取得提升。

[阅读原文](https://arxiv.org/abs/2604.26370)

## 内容

arXiv:2604.26370v2 Announce Type: replace
Abstract: Vision-language models have shown strong performance, but they often generalize poorly to specialized domains. While semi-supervised vision-language learning mitigates this limitation by leveraging a small set of labeled image-text pairs together with abundant unlabeled images, existing methods remain fundamentally pairwise and fail to model the global structure of multimodal representation manifolds. Most existing topology-based alignment methods rely on persistence diagram matching, which neither guarantees geometric alignment nor uses the image-text pairing information central to vision-language learning. We propose Topology-Aware Representation Alignment for Semi-Supervised Vision-Language Learning (ToMA), a framework that uses persistent homology to decompose pairwise relations into $H\_0$-death and $H\_1$-birth relations and aligns them across modalities through available cross-modal correspondences. This lightweight decomposition captures both connectivity and cycle-closing structure without constructing 2-simplices. Experiments show clear improvements on remote sensing, while fashion results reveal strong gains in classification and particularly strong retrieval improvements for difficult queries. Additional analysis shows that ToMA provides more consistent gains than alternative topology-based objectives and that lightweight $H\_1$-birth edges provide useful higher-order structural signals.
