---
title: "Reference Forcing: Long Video Generation with Region-Guided Drift Correction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21559"
tags: ["长视频生成", "漂移校正", "KV缓存"]
---

# Reference Forcing: Long Video Generation with Region-Guided Drift Correction

以首帧为外观参考并用区域注意力掩码训练教师，蒸馏到学生额外注意力路径，并做value校正，长视频主体与背景一致性提升。

[阅读原文](https://arxiv.org/abs/2611.21559)

## 内容

arXiv:2611.21559v1 Announce Type: new
Abstract: Long video generation should keep the subject and background consistent while supporting rich, natural motion. However, autoregressive models are often distilled with distribution matching distillation (DMD) over short windows, which does not train them to keep this consistency over long ranges. As a result, the subject and background can drift over time. Methods that manage the key-value (KV) cache retain or retrieve history to reduce drift. Yet this history may itself have drifted. We propose Reference Forcing, which uses the initial frames as an appearance reference. We first build a teacher that uses attention masks to force each region of a new frame to attend to the same region in the initial frames. The teacher finds these regions with off-the-shelf segmentation models. We then distill this behavior into a separate attention path of the student, which needs no external models at inference. We further introduce value correction, which corrects drifted values in the KV cache toward the matching values of drift-free initial frames. Experiments show that Reference Forcing achieves state-of-the-art subject and background consistency among long-video methods on different base models, and its advantage grows with video length. Ablations show both components are needed to gain consistency without losing motion. More visualizations and code are available at https://zhaosheng-thu.github.io/reference-force/
