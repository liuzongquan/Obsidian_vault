---
title: "Tri-path DINO: Feature Complementary Learning for Remote Sensing Multi-Class Change Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.01498"
tags: ["DINOv3", "变化检测", "遥感"]
---

# Tri-path DINO: Feature Complementary Learning for Remote Sensing Multi-Class Change Detection

提出Tri-path DINO架构，用互补特征学习提升遥感多类变化检测。

[阅读原文](https://arxiv.org/abs/2603.01498)

## 内容

arXiv:2603.01498v3 Announce Type: replace
Abstract: In remote sensing imagery, multi-class change detection (MCD) is crucial for fine-grained monitoring, yet it has long been plagued by feature ambiguity in change regions, which obscures subtle changes and hinders fine-grained discrimination under complex scene variations and scarce annotations. To address this, we propose the Tri-path DINO architecture, which adopts a multi-path decoupled complementary feature learning strategy to separately capture coarse-grained semantic features and fine-grained target-edge features. Specifically, we employ the DINOv3 pre-trained model as the backbone feature extraction network to learn coarse-grained features. An auxiliary path also adopts a siamese structure, progressively aggregating intermediate features from the siamese encoder to enhance the learning of fine-grained features. Finally, a multi-scale attention mechanism is introduced to augment the decoder network, where parallel convolutions adaptively capture and enhance contextual information under different receptive fields. The proposed method achieves state-of-the-art performance on Gaza-change, SECOND, and LandsatSCD, improving mIoU/$F\_{\mathrm{scd}}$ by 1.01\%/2.93\%, 0.67\%/2.84\%, and 1.22\%/1.51\%, respectively, over the best competing method. Grad-CAM visualizations further confirm that the main and auxiliary paths naturally focus on coarse-grained semantic changes and fine-grained structural details, respectively. This synergistic complementarity provides a robust and interpretable solution for advanced change detection tasks, offering a basis for rapid and accurate damage assessment.
