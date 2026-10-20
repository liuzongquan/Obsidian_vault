---
title: "Generative Spatiotemporal Data Augmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2512.12508"
tags: ["时空增强", "视频扩散", "数据增强"]
---

# Generative Spatiotemporal Data Augmentation

利用现成视频扩散模型生成视角与动态变化，作为低数据场景的时空数据增强手段。

[阅读原文](https://arxiv.org/abs/2512.12508)

## 内容

arXiv:2512.12508v2 Announce Type: replace
Abstract: We explore spatiotemporal data augmentation using video foundation models to diversify both camera viewpoints and scene dynamics. Unlike existing approaches based on simple geometric transforms or appearance perturbations, our method leverages off-the-shelf video diffusion models to generate realistic 3D spatial and temporal variations from a given image dataset. Incorporating these synthesized video clips as supplemental training data yields consistent performance gains in low-data settings, such as UAV-captured imagery where annotations are scarce. Beyond empirical improvements, we provide practical guidelines for (i) choosing an appropriate spatiotemporal generative setup, (ii) transferring annotations to synthetic frames, and (iii) addressing disocclusion - regions newly revealed and unlabeled in generated views. Experiments on COCO subsets and UAV-captured datasets show that, when applied judiciously, spatiotemporal augmentation broadens the data distribution along axes underrepresented by traditional and prior generative methods, offering an effective lever for improving model performance in data-scarce regimes.
