---
title: "Fiberpose: state-of-the-art fiber morphometry and instance segmentation with a distance-transform neural network"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22953"
tags: ["Fiberpose", "纤维分割", "距离变换"]
---

# Fiberpose: state-of-the-art fiber morphometry and instance segmentation with a distance-transform neural network

论文提出Fiberpose，以距离变换场回归实现纤维实例分割与形态测量，在独立SEM数据集上优于SAM2和Cellpose-SAM。

[阅读原文](https://arxiv.org/abs/2611.22953)

## 内容

arXiv:2611.22953v1 Announce Type: new
Abstract: Analysis of fibrous structures in SEM images is a routine task in biomedical engineering and materials science. However, most available methods for fiber quantification still rely on classical image binarization followed by simple post-processing. These approaches often produce unreliable results in images with weak boundaries, heterogeneous contrast, and densely packed fibers. Here, we introduce Fiberpose, a framework that reformulates fiber analysis as direct regression of a smooth distance-transform (DT) field, together with a novel set of geometry-based algorithms specifically adapted to this representation. The predicted field directly encodes fiber geometry, while the accompanying algorithms enable instance reconstruction and measurement of diameter and orientation within a unified workflow. The framework is implemented as a standalone Python desktop application and a web tool https://fiberpose.org. On an independent dataset of fibrous SEM images, Fiberpose achieved state-of-the-art instance-segmentation accuracy in comparison with SAM2 and Cellpose-SAM, and more accurate diameter measurements than DiameterJ, Fibar and GIFT. The method remains effective in dense and weakly contrasted regions and shows qualitative generalization across microscopy modalities not represented in the training data. Fiberpose therefore provides an interpretable geometric representation and an automated pipeline for reproducible quantitative characterization of fibrous materials.
