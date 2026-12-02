---
title: "GALA: Gallery-Level Alignment for Real-Life Vision Decoding from EEG"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24206"
tags: ["EEG解码", "跨被试泛化", "在线校准"]
---

# GALA: Gallery-Level Alignment for Real-Life Vision Decoding from EEG

提出免标签在线校准方法GALA，将新受试者EEG图像检索top-1从28%提升至67%。

[阅读原文](https://arxiv.org/abs/2611.24206)

## 内容

arXiv:2611.24206v2 Announce Type: replace
Abstract: Neural decoding of visual experience from electroencephalography (EEG) has achieved strong performance in intra-subject settings, but current methods fail to generalize across individuals: in cross-subject EEG-to-image retrieval on the standard 200-way benchmark THINGS-EEG2, top-1 accuracy drops from above 80% within subjects to about 32% for an unseen subject. Adapting a pre-trained encoder to new subjects and sessions typically requires labeled data, a bottleneck that limits practical deployment. In a practical brain-computer interface (BCI), however, the possible outcomes are known in advance and form a gallery of candidates, and the unlabeled EEG of the user accumulates as soon as the device is used. We propose a new setting, incremental transductive calibration, a form of online test-time adaptation in which the decoder is calibrated regularly on all the unlabeled EEG received so far and on the known gallery, without any labels. It is closer to a deployed BCI than the zero-shot and batch evaluations in current use. In our protocol, queries arrive one at a time, with unknown and possibly unequal frequencies, and each query is decoded before it is used for calibration. We introduce GALA (GAllery-Level Alignment), a label-free calibration method that registers the unlabeled EEG embeddings onto the gallery through shrinkage whitening, hubness correction and an optimal-transport (Sinkhorn-Procrustes) alignment with query frequencies estimated from the buffer, updated after every query. On THINGS-EEG2, with a gallery of 200 images, it raises the top-1 accuracy on a new subject from 28% to 67% over 53 minutes of use. Across 60 evaluation settings that vary the gallery size, the query frequencies and the number of repetitions averaged per query, GALA is the most accurate label-free method in every setting, 6.6 points above the best competing method on average at the end of the stream.
