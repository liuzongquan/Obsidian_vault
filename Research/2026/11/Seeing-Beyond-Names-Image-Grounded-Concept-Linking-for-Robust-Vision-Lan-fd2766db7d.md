---
title: "Seeing Beyond Names: Image-Grounded Concept Linking for Robust Vision-Language Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29735"
tags: ["概念链接", "CLIP", "词汇偏移"]
---

# Seeing Beyond Names: Image-Grounded Concept Linking for Robust Vision-Language Recognition

研究发现类别名替换可使CLIP Top-1降14.8-17.6点，提出免训练图像锚定概念链接改善预测。

[阅读原文](https://arxiv.org/abs/2611.29735)

## 内容

arXiv:2611.29735v1 Announce Type: new
Abstract: A zero-shot vision-language classifier is highly sensitive to the class names it receives. Even when images remain unchanged, replacing familiar labels with synonyms, abbreviations, or ontology terms can significantly alter predictions. We investigate this \emph{vocabulary shift} using a leakage-free evaluation protocol across Tiny ImageNet, ImageNet-R, ImageNet-A, and ImageNetV2. With CLIP ViT-B/16, alternative class names reduce top-1 accuracy by $14.8$--$17.6$ percentage points. To address this issue, we propose \emph{image-grounded concept linking}, a training-free method that maps class names to visual concepts and uses a reliability gate to improve predictions. The method outperforms a template ensemble across all four datasets, achieving a pooled gain of $1.8$ points. We further evaluate five vision-language backbones across four datasets. Our method improves performance in $16$ of $20$ backbone--dataset combinations, with no significantly negative results. It also reduces pooled negative log-likelihood across all five backbones. Stronger text linking and transductive refinement provide no consistent improvements, suggesting that accurate visual class-name linking remains the main challenge. A second CLIP ViT-B/16 seed confirms the improvement on ImageNetV2, but not on ImageNet-A.
