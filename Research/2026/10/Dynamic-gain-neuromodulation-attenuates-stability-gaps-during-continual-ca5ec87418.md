---
title: "Dynamic gain neuromodulation attenuates stability gaps during continual joint training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2507.14056"
tags: ["动态增益", "持续学习", "稳定性差距"]
---

# Dynamic gain neuromodulation attenuates stability gaps during continual joint training

提出动态增益缩放两时间尺度优化方法，在持续联合训练中缓解任务切换的稳定性差距。

[阅读原文](https://arxiv.org/abs/2507.14056)

## 内容

arXiv:2507.14056v4 Announce Type: replace-cross
Abstract: Recent work in continual learning has highlighted the stability gap -- a temporary performance drop on previously learned tasks when new ones are introduced. This phenomenon reflects a mismatch between rapid adaptation and strong retention at task boundaries, underscoring the need for optimization mechanisms that balance plasticity and stability over abrupt distribution changes. While optimizers such as momentum-SGD and Adam introduce implicit multi-timescale behavior, they still exhibit pronounced stability gaps. Importantly, these gaps persist even under ideal joint training, making it crucial to study them in this setting to isolate their causes from other sources of forgetting. Motivated by how noradrenergic (neuromodulatory) bursts transiently increase neuronal gain under uncertainty, we introduce a dynamic gain scaling mechanism as a two-timescale optimization technique that balances adaptation and retention by transiently increasing the effective update magnitude while dynamically reparameterizing the weights governing the forward pass, thereby empirically mitigating transition-induced curvature amplification. Across domain- and class-incremental MNIST, CIFAR, and mini-ImageNet benchmarks under task-agnostic joint training, dynamic gain scaling effectively attenuates stability gaps while maintaining competitive accuracy, improving robustness at task transitions.
