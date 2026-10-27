---
title: "On Detection Reliability for Small Object Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 65
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34432"
tags: ["小目标分割", "检测框可靠性", "YOLO26"]
---

# On Detection Reliability for Small Object Segmentation

以腺病毒颗粒为小目标检验检测框限定分割范围的可靠性，发现部分分割预测落在框外或完全缺失。

[阅读原文](https://arxiv.org/abs/2610.34432)

## 内容

arXiv:2610.34432v1 Announce Type: new
Abstract: This study investigates whether predicted bounding boxes are reliable for determining where small-object segmentation should be performed without risking false negatives outside those boxes. The investigation leverages adenovirus particles as small objects, YOLO26x for detection, YO-LO26x-Sem for segmentation, and Mask R-CNN for both detection and segmentation. Segmenta-tion-model predictions were matched to ground-truth adenovirus masks or reference objects using their centroids, with ground-truth mask centroids preferred over ground-truth bounding-box centroids as references for matching. Matched predicted-mask centroids were considered as inside at least one detector-predicted bounding box or outside all such boxes, while ground-truth masks without matched predictions were recorded as having no matched segmentation. For the YOLO26 models, 34 reference objects (47.89%) had matched segmentation centroids inside at least one pre-dicted box, 8 (11.27%) had centroids outside all predicted boxes, and 29 (40.85%) had no matched predicted segmentation. For the Mask R-CNN model, the corresponding counts were 69 (97.18%), 0 (0.00%), and 2 (2.82%). These preliminary experiments demonstrated that restricting segmentation to detector-predicted bounding boxes risks excluding matched segmentation predictions outside those boxes, potentially introducing false negatives.
