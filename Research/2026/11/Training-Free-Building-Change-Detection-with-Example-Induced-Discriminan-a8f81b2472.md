---
title: "Training-Free Building Change Detection with Example-Induced Discriminants"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22964"
tags: ["LIND", "建筑变化检测", "免训练"]
---

# Training-Free Building Change Detection with Example-Induced Discriminants

论文提出免训练框架LIND，用区域特征对比构造可复用线性建筑分类器，实现跨数据集建筑变化检测。

[阅读原文](https://arxiv.org/abs/2611.22964)

## 内容

arXiv:2611.22964v1 Announce Type: new
Abstract: Building change detection (BCD) relies on dense annotations that are costly to collect across regions. A few annotated examples offer a more economical way to specify the target, but change maps provide incomplete building supervision: they label only changed buildings and leave the building-containing date unspecified. Our key observation is that these annotations nevertheless reveal features that recognize buildings in other images, including unchanged ones. We present Linear INduced Discriminants (LIND), a training-free framework that turns regional feature contrasts into a reusable linear building classifier. Using a single frozen vision transformer, it unifies building recognition and temporal comparison in the same feature space. This approach requires neither text prompts nor an auxiliary segmentation model. Only one parameter is tuned on a single validation dataset and then kept fixed across datasets and shot settings. Extensive experiments demonstrate strong detection accuracy, cross-dataset transfer, and efficient inference, with extensions to other semantic classes and broader land-cover changes. Change annotations thus provide a compact visual specification for detection in new scenes. Code: https://github.com/lzcn/lind
