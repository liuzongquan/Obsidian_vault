---
title: "Data-dependency profiles of learning algorithms and two ways to forget your training set"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00583"
tags: ["数据依赖", "稳定性", "遗忘成本"]
---

# Data-dependency profiles of learning algorithms and two ways to forget your training set

系统比较多种数据依赖度量，发现降容量与加噪声是降低依赖的两条路径。

[阅读原文](https://arxiv.org/abs/2612.00583)

## 内容

arXiv:2612.00583v1 Announce Type: cross
Abstract: Learning theory offers many ways of saying that an algorithm "does not depend much on its training sample": stability, replicability, differential privacy (DP), conditional mutual information (CMI), compression, memorisation, robustness to dropping data and the cost of unlearning an example. Do these data-dependency notions agree in practice for commonly used learning algorithms, and does depending little on the data always mean needing fewer data? We measure these notions side-by-side, picking one CPU-cheap proxy for each, for classification (21 learners on 22 binary and 4 multi-class tabular datasets) and regression (20 learners, 13 datasets), and summarise each learner by a data-dependency profile. Stability, replicability, CMI and memorisation form one cluster; compression and drop-robustness are separate axes. The main finding is that there are two routes to low data dependency. Reducing capacity lowers dependency and makes learning saturate sooner. Injecting noise also lowers dependency but slows learning, in proportion to the noise-to-signal ratio of training, whether or not the noise carries a privacy guarantee. Pooling learners that took different routes therefore hides the relation between dependency and sample efficiency. Within-family dials (one hyperparameter turned at a time), including in a convolutional network on CIFAR-10 images, support this. Unlearning cost belongs to the stability cluster, yet it divides the noise route: with output perturbation, deleting an example is nearly free; with per-example noise, as in noisy gradient descent, it costs as much as re-seeding. Privacy audits require a new random seed for every model, and CMI bounds are informative, unlike compression bounds.
