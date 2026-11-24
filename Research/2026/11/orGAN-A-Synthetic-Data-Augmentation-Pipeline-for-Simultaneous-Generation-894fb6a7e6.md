---
title: "orGAN: A Synthetic Data Augmentation Pipeline for Simultaneous Generation of Surgical Images and Ground Truth Labels"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2506.14303"
tags: ["orGAN", "StyleGAN3", "手术图像"]
---

# orGAN: A Synthetic Data Augmentation Pipeline for Simultaneous Generation of Surgical Images and Ground Truth Labels

提出orGAN流程，基于硅胶模拟器官与StyleGAN3生成带标注手术出血图像，混合数据Dice达0.635。

[阅读原文](https://arxiv.org/abs/2506.14303)

## 内容

arXiv:2506.14303v2 Announce Type: replace-cross
Abstract: Deep learning for surgical image analysis is constrained by limited data diversity, ethical restrictions, high acquisition costs, and the scarcity of accurately annotated bleeding datasets, making reliable bleeding localization particularly challenging. To address these limitations, we propose orGAN, a modular framework that generates realistic, fully annotated synthetic surgical bleeding images together with recoverable point-level supervision. To overcome the ethical and cost barriers of real surgical data, the pipeline is trained on silicone-based mimicking organs that reproduce tissue properties, using an enhanced StyleGAN3 generator coupled with Relational Positional Learning to embed bleeding coordinates, a Surgical Label Detection Algorithm to recover coordinate and mask labels, and a fine-tuned LaMa inpainting network to restore clean image-label pairs. To compensate for scarce annotations, Bleeding Alert Map (BAM) localization models are trained on a blend of synthetic and mimicking-organ images. The enhanced StyleGAN3 attains an Inception Score of 2.24, and the inpainting network preserves realism at a mean SSIM of 0.98. The blended model outperforms both single-source baselines, reaching a Dice coefficient of 0.635 on paired bleeding frames. With a stronger Pix2PixHD backbone, Dice rises to 0.893 with a centroid error of 6.3 pixels. On real Hamlyn surgical video, the blended model achieves a frame-level accuracy of 0.858 and a bleeding-frame detection rate of 0.998 on Hamlyn 2, where all 500 frames were annotated as bleeding-positive. These results show that combining realistic synthetic images with mimicking-organ data is an effective, ethical, and economical strategy for developing surgical AI under limited annotated data.
