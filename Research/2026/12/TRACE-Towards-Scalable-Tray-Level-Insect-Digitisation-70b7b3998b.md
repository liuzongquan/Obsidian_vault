---
title: "TRACE: Towards Scalable Tray-Level Insect Digitisation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03718"
tags: ["TRACE", "昆虫数字化", "3D重建"]
---

# TRACE: Towards Scalable Tray-Level Insect Digitisation

提出托盘级昆虫批量数字化流程，用提示驱动视频分割跨帧保持个体身份，自动切分并重建各标本。

[阅读原文](https://arxiv.org/abs/2612.03718)

## 内容

arXiv:2612.03718v1 Announce Type: new
Abstract: Digitising insect collections at scale remains a challenging and labour-intensive process, as existing 3D reconstruction pipelines typically require specimens to be isolated before image acquisition. We present an automated pipeline for reconstructing multiple insect specimens captured simultaneously within a single tray. Our approach leverages prompt-driven video segmentation to detect insects and propagate object masklets across an image sequence while maintaining persistent object identities. These tracked identities are used to automatically partition the captured images into per-specimen datasets, enabling independent 3D reconstruction without manual intervention. The pipeline also segments specimen labels, providing a groundwork for integrating visual reconstruction with specimen metadata. We evaluate the proposed pipeline on a newly collected dataset comprising sixteen trays containing between one and twenty insect specimens of varying sizes and densities. Experimental results demonstrate reliable identity propagation across viewpoints and successful generation of individual reconstruction datasets from complex multi-specimen scenes. The proposed pipeline significantly reduces manual processing and represents a step toward scalable, automated digitisation of natural history collections.
