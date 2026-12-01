---
title: "Synthetic-to-Real Imagery Substitution and Augmentation for Multispectral Landmine Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40200"
tags: ["地雷检测", "合成数据", "多光谱"]
---

# Synthetic-to-Real Imagery Substitution and Augmentation for Multispectral Landmine Detection

评估合成多光谱图像替代真实地雷数据，替换一半真实图仅降1.7-2.6% mAP，但混比未超真实训练。

[阅读原文](https://arxiv.org/abs/2611.40200)

## 内容

arXiv:2611.40200v1 Announce Type: new
Abstract: Landmines caused more than 6,000 recorded casualties in 2024. Of these casualties, 90% were civilians, and nearly half of those civilians were children. Unmanned aerial systems (UAS) equipped with multispectral sensors and computer vision models can accelerate demining operations by detecting surface-laid mines. However, detection accuracy is constrained by scarce labeled landmine training data, which is difficult to collect and rarely matches the environment where models deploy. This research evaluates whether synthetic imagery can close this data gap by testing sixteen training datasets spanning several real-to-synthetic ratios. We trained two computer vision models, YOLOv11 and RF-DETR, on each unique dataset, producing 32 models. We evaluated every model on a test dataset of 1,320 real RGB-LWIR images, covering 264 combinations of season, illumination, altitude, and sensor fusion level. Synthetic imagery came from three sources: Blender scenes constructed using a Vision Language Model (VLM), a Generative Adversarial Network (GAN) applied to real-world imagery, and the same GAN applied to the Blender-VLM renders. Replacing half of the real imagery with Blender renders or GAN-refined real images reduced mean average precision (mAP@0.5) by only 1.7 to 2.6%, whereas the same substitution using GAN-refined Blender-VLM renders reduced performance by 17.3 to 19.9%. No training dataset ratio mix outperformed real-only training. However, augmenting the complete real-world dataset with all synthetic sources increased YOLOv11 from 71.4% to 76.3% mAP, while RF-DETR performed best on real imagery alone. These results demonstrate that synthetic imagery can replace up to half of a real multispectral training dataset with negligible performance loss.
