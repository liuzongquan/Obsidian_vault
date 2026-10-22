---
title: "Weakly Supervised Fish Segmentation through Point-Supervised Tracking and Motion-Informed Language"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29047"
tags: ["鱼类分割", "点监督", "DeepFish"]
---

# Weakly Supervised Fish Segmentation through Point-Supervised Tracking and Motion-Informed Language

提出仅需每鱼一次点击标注的弱监督鱼类分割流程，结合点跟踪与运动语言提示在DeepFish上提升前景mIoU。

[阅读原文](https://arxiv.org/abs/2610.29047)

## 内容

arXiv:2610.29047v1 Announce Type: new
Abstract: Understanding the properties of fish populations is increasingly important. Analyzing fish length, width, and mass is integral to maintaining healthy stock in the aquaculture industry, while counting wild fish populations supports marine conservation and coastal reef restoration efforts. Deep learning-based segmentation models offer a promising means of obtaining such information at scale. Most of these models, however, require costly and time-consuming per-pixel segmentation labels for training, which can take up to two minutes per fish to annotate manually. To address this inefficiency, we propose a weakly supervised segmentation pipeline that requires only point-labeled data (one click per fish) to produce accurate segmentation masks. Our pipeline consists of four stages. First, a point-supervised tracker predicts point annotations for each frame. These points are then converted into motion-informed language expressions, which guide a language-conditioned segmentation model (LMPM++) to capture temporal consistency and produce candidate segmentation masks. Finally, optical flow and background subtraction are applied as post-processing filters to suppress noise from incorrect segmentations. Experiments on the DeepFish dataset show improvement in foreground mean intersection over union (mIoU) as compared to baseline models.
