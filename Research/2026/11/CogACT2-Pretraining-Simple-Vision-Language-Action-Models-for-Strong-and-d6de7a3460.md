---
title: "CogACT2: Pretraining Simple Vision-Language-Action Models for Strong and Generalizable Robotic Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37948"
tags: ["CogACT2", "VLA", "ImageAct"]
---

# CogACT2: Pretraining Simple Vision-Language-Action Models for Strong and Generalizable Robotic Manipulation

CogACT2以2.4B参数的简洁VLA架构结合相机空间动作统一与ImageAct监督，在仿真与三台真机上表现强劲。

[阅读原文](https://arxiv.org/abs/2611.37948)

## 内容

arXiv:2611.37948v1 Announce Type: cross
Abstract: Since the emergence of vision-language-action (VLA) models, research in generalist robot manipulation has increasingly focused on more complex models, incorporating diverse priors and broader modeling frameworks. While they have delivered increasingly strong results, we investigate how far a simple, general-purpose VLA architecture can go through effective supervision and pretraining. We present CogACT2, a deliberately simple VLA model for generalist robot manipulation. Our model combines a vision-language model with an action transformer and contains only 2.4B total parameters. We curate heterogeneous robot demonstrations and unify their actions in camera space through robust calibration. To extend supervision, we introduce ImageAct, which uses scene geometry to convert still images into robot motion targets. Despite its simplicity and compact size, our model outperforms a broad range of state-of-the-art models on diverse simulation benchmarks and achieves strong performance across three real robots on bimanual manipulation and dexterous hand tasks. Comprehensive analysis demonstrates the effectiveness of ImageAct and identifies key training and inference choices that contribute to strong VLA performance. These results demonstrate that simple VLA architectures can achieve strong generalist manipulation capabilities through scalable supervision and effective pretraining.
