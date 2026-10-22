---
title: "ER-Chord: Spatially Consistent One-Step Image Editing via Equal-Energy Reliability Redistribution"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29248"
tags: ["ER-Chord", "一步图像编辑", "空间一致性"]
---

# ER-Chord: Spatially Consistent One-Step Image Editing via Equal-Energy Reliability Redistribution

提出免训练免反演的ER-Chord，按局部可靠性重分配编辑能量，改善一步扩散编辑的空间一致性与原图保留。

[阅读原文](https://arxiv.org/abs/2610.29248)

## 内容

arXiv:2610.29248v1 Announce Type: new
Abstract: One-step generative models enable fast text-guided image editing, yet they often introduce unintended changes to regions that should remain unchanged. Temporal aggregation stabilizes editing fields across noise levels, but leaves their spatial allocation insensitive to local variations in reliability. Consequently, temporal stability alone does not ensure spatially consistent editing. To address this lim- itation, we propose ER-Chord, a training-free and inversion-free framework for reliability-guided spatial redistribution. Our key insight is that agreement between editing fields at neighboring noise levels provides a local reliability signal for allocating editing strength. We formulate this allocation as an equal-energy op- timization that redistributes control energy according to local reliability while preserving the original editing directions and total control energy. This formu- lation admits a unique global solution that can be efficiently computed using existing field evaluations, requiring no additional denoiser calls. Experiments on two benchmarks, PIE-Bench and TEdBench, demonstrate improvements over state-of-the-art one-step editing baselines, achieving superior source preservation alongside consistent gains across multiple generative backbones.The project page is at https://github.com/Peizeli1/ER-Chord.
