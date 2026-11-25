---
title: "Modular Neural Image Signal Processing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.08564"
tags: ["神经ISP", "模块化设计", "角色保留训练"]
---

# Modular Neural Image Signal Processing

提出角色保留的两级训练模块化神经ISP，0.5-3.9M参数在S24画风与FiveK上取得SOTA或接近性能。

[阅读原文](https://arxiv.org/abs/2512.08564)

## 内容

arXiv:2512.08564v4 Announce Type: replace
Abstract: Neural image signal processing (ISP) pipelines have largely abandoned the modular design of classical ISPs in favor of black-box networks, gaining expressiveness but losing interpretability, controllability, and the ability to swap or extend stages. Reintroducing modularity exposes a tradeoff: pipelines built from fixed operators or fixed neural proxies preserve interpretability but limit expressiveness, while jointly optimizing the proxies recovers expressiveness but often entangles functional roles across stages. We present a practical role-preserving and yet expressive neural ISP built on a two-level training strategy. At the module level, components with available ground truth are optimized separately to preserve functional decomposition. At the operator level, where intermediate ground truth is impractical to obtain, operators are trained jointly under final-image supervision but kept aligned with their roles via architectural design and role specific losses. The resulting framework is simultaneously interpretable, controllable, and expressive, enabling operator-level adjustment, targeted debugging, multi-style extension without full-pipeline retraining, and rendering of raw images from unseen cameras by swapping the camera specific modules. Lightweight at 0.5-3.9M parameters, our ISP achieves state-of-the-art results on most S24 picture styles and competitive performance on MIT-Adobe FiveK at a fraction of the parameter count of the closest neural ISPs. Code and the photo-editing tool are available at https://github.com/mahmoudnafifi/modular\_neural\_isp.
