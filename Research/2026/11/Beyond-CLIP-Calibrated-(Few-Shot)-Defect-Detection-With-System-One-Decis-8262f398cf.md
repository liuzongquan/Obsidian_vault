---
title: "Beyond CLIP: Calibrated (Few-Shot) Defect Detection With System One Decision Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41199"
tags: ["少样本缺陷检测", "Jev", "概率校准"]
---

# Beyond CLIP: Calibrated (Few-Shot) Defect Detection With System One Decision Models

在每类仅两张参考图下用Jev与Clef-Flash做缺陷检测，五个制造案例精度优于CLIP，并提出文本描述自动精修与概率校准。

[阅读原文](https://arxiv.org/abs/2610.41199)

## 内容

arXiv:2610.41199v1 Announce Type: cross
Abstract: Cameras and vision sensors are widely used for product and process inspection in manufacturing environments. Traditionally, this process required thousands of images of both nominal and defective products to train such models. Recent research shows that vision transformer (ViT) models, such as CLIP, can reduce this requirement to 50-100 images per nominal and defective class. However, collecting even 50 defective images can be difficult in high-yield or low-volume manufacturing processes. In this paper, we examine the utility of two recently proposed structured decision models (Jev and Clef-Flash) in applications using as few as k=2 reference images per class at inference. In the process, we provide three main contributions: (a) a framework for k-shot learning of these models for image classification/inspection applications; (b) an agentic approach for automatically refining the text descriptions that guide image classification in these decision models; and (c) an approach to calibrate the resulting defect probabilities to improve their reliability for inspection decisions. We test these contributions in five manufacturing case studies. Using two reference images per class, both Jev and Clef-Flash outperform CLIP's test accuracies with the same references (0.75-1.00 [Jev] and 0.71-0.99 [Clef-Flash] vs 0.67-0.84 [CLIP]). Furthermore, we show that our agentic refinement of text descriptions significantly improves accuracy across 6 of 8 model-application combinations, and our calibration approach reduces the Brier score in 13 of the 15 model-application configurations. To support the reproducibility of our work, we provide our replication code and have created the R "decisions" package for evaluating additional models. We also provide a publicly available web app that allows practitioners to inspect their own images with no code.
