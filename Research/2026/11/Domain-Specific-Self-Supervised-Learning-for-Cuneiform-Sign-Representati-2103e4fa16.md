---
title: "Domain-Specific Self-Supervised Learning for Cuneiform Sign Representation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28712"
tags: ["CuneiMAE", "楔形文字", "自监督预训练"]
---

# Domain-Specific Self-Supervised Learning for Cuneiform Sign Representation

在90万无标注楔形文字片段上预训练MAE模型CuneiMAE，线性探针准确率43.7%，显著优于ImageNet预训练基线。

[阅读原文](https://arxiv.org/abs/2611.28712)

## 内容

arXiv:2611.28712v1 Announce Type: new
Abstract: Recognizing cuneiform signs is challenging: sign shapes vary across historical periods, scribal practices, and preservation conditions, while expert annotations are scarce. We study whether domain-specific self-supervised pretraining yields better cuneiform sign representations than generic natural-image pretraining. We pretrain a masked autoencoder, CuneiMAE, on over 900K unlabeled sign crops and compare it with ImageNet-pretrained MAE, CLIP, and DINOv2 on a 218-class sign recognition benchmark. CuneiMAE learns substantially stronger frozen representations (43.7% linear-probe accuracy vs. 25.2% for ImageNet-MAE), with gains over ImageNet-MAE on cross-period transfer. Under fine-tuning, CuneiMAE outperforms ImageNet-pretrained baselines on our internal benchmark, with the largest gains when labels are scarce (+20.4 pp over ImageNet-MAE with 1% of labels). On an external benchmark, CuneiMAE reaches 69.9% top-1 accuracy after fine-tuning, about 8 pp above the ResNet-18 baseline from prior work. Explicit structural priors, such as edge-guided masking and part bottlenecks, do not improve over standard masked reconstruction. Overall, domain-specific self-supervision shows strong performance on cuneiform recognition tasks, particularly when labels are limited.
