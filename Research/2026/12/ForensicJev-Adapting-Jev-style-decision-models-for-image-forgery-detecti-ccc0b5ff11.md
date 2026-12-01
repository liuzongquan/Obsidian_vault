---
title: "ForensicJev: Adapting Jev-style decision models for image forgery detection and source attribution"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41318"
tags: ["ForensicJev", "图像取证", "来源归因"]
---

# ForensicJev: Adapting Jev-style decision models for image forgery detection and source attribution

提出ForensicJev，将图像伪造检测与来源归因统一为选择任务，共享骨干与分类头。

[阅读原文](https://arxiv.org/abs/2611.41318)

## 内容

arXiv:2611.41318v1 Announce Type: new
Abstract: This paper introduces ForensicJev, the first Jev-style framework to unify image forgery detection and source attribution. We formulate both tasks as choice tasks, casting forgery detection as binary choice and source attribution as variable-length multiple choice. Under this unified formulation, the backbone parameters and classification head are shared across both tasks. To prevent candidate-position bias, we design a candidate shuffling mechanism during training. We further construct a benchmark for forgery detection and source attribution covering 85 forgery sources. On this benchmark, ForensicJev outperforms specialist detectors and performs on par with or surpasses visual foundation models across both tasks, achieving the highest detection average precision of 97.39% and the highest 85-way source attribution accuracy of 62.32%.
