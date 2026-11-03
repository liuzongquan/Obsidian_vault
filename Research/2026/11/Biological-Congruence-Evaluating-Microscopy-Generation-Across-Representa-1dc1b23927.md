---
title: "Biological Congruence: Evaluating Microscopy Generation Across Representations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 64
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01850"
tags: ["生物一致性", "显微图像生成", "评测框架"]
---

# Biological Congruence: Evaluating Microscopy Generation Across Representations

论文提出生物一致性评估原则，并构建联合生成显微图像与实例掩码的扩散框架研究跨表征一致性。

[阅读原文](https://arxiv.org/abs/2611.01850)

## 内容

arXiv:2611.01850v1 Announce Type: new
Abstract: Generative models increasingly produce realistic microscopy images, yet conventional evaluation primarily characterizes visual fidelity and distributional coverage rather than the biological information represented by synthetic data. We introduce biological congruence as an evaluation principle describing whether biologically relevant information forms a coherent description across representations and remains consistent with its empirical biological context. To study this principle, we develop a text-conditioned diffusion framework that jointly generates microscopy images and instance masks, exposing the same generated biological state through conditioning, visual appearance, and instance structure. Across prompt--mask, prompt--image, image--mask, and population-level analyses, we find strongly feature-dependent behavior: density and confluency are consistently preserved, morphology exhibits recurrent disagreement, while nearest-neighbor distance reveals that strong image--mask agreement can coexist with weaker conditioning and population fidelity. Stress testing increasingly unsupported phenotype combinations further shows that target controllability can increase while untargeted phenotypes reorganize and the complete generated state moves toward configurations better supported by real data. These findings demonstrate that generative quality, controllability, cross-representation agreement, and population fidelity capture complementary properties, motivating biological congruence as a relational perspective for evaluating scientific generative models.
