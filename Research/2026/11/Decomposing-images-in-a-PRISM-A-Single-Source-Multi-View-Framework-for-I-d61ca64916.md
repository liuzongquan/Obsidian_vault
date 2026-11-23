---
title: "Decomposing images in a PRISM: A Single-Source Multi-View Framework for Image Representation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26726"
tags: ["PRISM", "单源多视图", "图像表征"]
---

# Decomposing images in a PRISM: A Single-Source Multi-View Framework for Image Representation

提出单源图像多视图表征框架PRISM，七个数据集上优于WND-CHARM并与深度特征互补。

[阅读原文](https://arxiv.org/abs/2611.26726)

## 内容

arXiv:2611.26726v1 Announce Type: new
Abstract: Multi-view learning has shown that combining complementary views can improve predictive performance, yet many datasets provide a single raw source of information. How can multiple useful views be constructed from one source? We propose PRISM (Plural Representations of Images via Structural Maps), a framework that transforms an image into representations with distinct inductive biases through explicit structural maps, together with a protocol for measuring what each view contributes. We evaluate PRISM-HD, a hand-designed instantiation of PRISM in which the constructed views are summarized through representation-specific descriptors, on three artistic and four non-artistic image datasets. Analyses at a fixed feature budget show that the gains of the structural views are not explained by feature dimensionality alone. PRISM-HD by itself outperforms WND-CHARM on all seven datasets. Moreover, PRISM-HD and Fisher Vector provide complementary predictive signals: their equal-weight combination improves over the better individual representation by 5--8 percentage points on the artistic datasets. When combined with fine-tuned deep networks through a fixed parameter-free fusion rule, the PRISM-based representation improves performance on four of seven datasets and leaves it statistically unchanged on the remaining three, indicating that the constructed views provide predictive signals that are complementary to learned deep representations.
