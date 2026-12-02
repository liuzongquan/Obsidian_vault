---
title: "Surgical action triplet segmentation with additional frame-labeled training images: A paired evaluation of detection and instrument-level action attribution"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00958"
tags: ["TarCoNet", "手术动作分割", "CholecTriplet"]
---

# Surgical action triplet segmentation with additional frame-labeled training images: A paired evaluation of detection and instrument-level action attribution

在腹腔镜手术数据上配对评估加入帧级标注图像对器械-动作三元组分割与器械级动作归属的影响。

[阅读原文](https://arxiv.org/abs/2612.00958)

## 内容

arXiv:2612.00958v1 Announce Type: new
Abstract: When two laparoscopic graspers retract different organs, frame-level labels record both instrument-verb-target triplets. We tested whether adding frame-labeled images improves detection and helps assign each action to the correct instrument mask. Within each pair, both runs started from identical weights and followed the same update schedule on 15,327 instance-annotated CholecTriplet-Seg frames. One run also sampled from 41,829 frame-labeled CholecT50 images, pooling triplet scores across candidate instruments. On eight test cholecystectomies, pooled average precision (AP) for joint mask and triplet detection rose by 2.96 and 2.65 points for two fine-tuning seeds of the target-conditioned competition network (TarCoNet) and by 1.63 points for Mask2Former-Triplet. Most of each gain came from triplets already represented in the instance annotations. In 639 frames where instruments of the same type had different triplets, all three comparisons yielded higher AP. Two also yielded more correct assignments. For the second TarCoNet seed, AP rose by 3.18 points while correct assignments fell from 694 to 660 among the 1,642 annotated instrument instances. For systems that report one action per instrument, we recommend pairing detection AP with the fraction of annotated instruments matched to a mask carrying the correct top-ranked triplet.
