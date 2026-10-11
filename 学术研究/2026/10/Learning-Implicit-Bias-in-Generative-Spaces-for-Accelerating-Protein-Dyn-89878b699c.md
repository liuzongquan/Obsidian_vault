---
title: "Learning Implicit Bias in Generative Spaces for Accelerating Protein Dynamics Emulation"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 78
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.01833"
tags: ["蛋白质动力学", "隐式偏置", "生成模拟器"]
---

# Learning Implicit Bias in Generative Spaces for Accelerating Protein Dynamics Emulation

在预训练蛋白质动力学生成器中引入历史相关隐式偏置，零样本折叠蛋白覆盖速度最高加快约37倍。

[阅读原文](https://arxiv.org/abs/2606.01833)

## 内容

arXiv:2606.01833v2 Announce Type: replace-cross
Abstract: Generative emulators of protein dynamics produce plausible trajectories at a fraction of the cost of molecular dynamics, but they inherit their training distribution and tend to revisit known states rather than reach rare ones under long-horizon extrapolation. Inspired by classical enhanced sampling, we introduce an implicit, history-dependent bias in the generative space of a pretrained emulator. Specifically, a history-aware score estimator augments the frozen emulator with a distance-weighted bias that steers reverse-time sampling away from previously generated structures, regularized by an environment-support term. To preserve structural validity at long horizons, a score-based refinement step re-projects drifted samples onto the data manifold using the frozen emulator. Our experiments demonstrate that the method (i) raises diversity by $35\%$ on DynamicPDB-80; (ii) on $12$ zero-shot Fast-Folding proteins, the learned bias alone reaches the unbiased emulator's coverage up to ${\sim}15\times$ faster, and pairing it with refinement reaches the coverage up to ${\sim}37\times$ faster while covering ${\sim}3\times$ as many low-energy states. Code will be released soon.
