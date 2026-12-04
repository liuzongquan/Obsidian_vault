---
title: "CLOSURE-VLA: Narrow Visual States for Efficient Robot Policies"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05230"
tags: ["CLOSURE-VLA", "窄视觉状态", "机器人策略加速"]
---

# CLOSURE-VLA: Narrow Visual States for Efficient Robot Policies

提出CLOSURE-VLA将全宽计算与注意力访问解耦，仅64个视觉位置保持全宽，LIBERO平均成功率96.35%并获1.34至1.91倍加速。

[阅读原文](https://arxiv.org/abs/2612.05230)

## 内容

arXiv:2612.05230v1 Announce Type: cross
Abstract: Robot policies run hundreds of visual positions at full width each time they predict an action. CLOSURE-VLA allocates full-width computation and attention access separately. After a shared prefix, 64 visual positions stay wide and the other 448 carry independently updated 128-dimensional states at their original positions. We freeze the backbone and fit the narrow pathway on demonstrations using student-path readouts on OpenVLA-OFT, prefix key/value targets on flow policies, and action supervision on both. On OpenVLA-OFT, CLOSURE reaches 96.35% average LIBERO success versus 96.95% for dense, with a 1.91x decoder-trunk and 1.34x full-policy speedup. Against matched-prefix dense, full-policy speedups average 1.30x on $\pi\_0$ and 1.31x on $\pi\_{0.5}$. Success is 89.90% and 96.30%, compared with 93.10% and 96.75% for the native dense policies. On 400 paired $\pi\_0$ starts, CLOSURE solves 362 episodes and spatial-PCA deletion at K88 solves 262. Their full-policy median latencies differ by at most 0.55 ms per suite on an A800. On $\pi\_{0.5}$, CLOSURE solves 390/400 starts versus 341/400 for spatial-PCA deletion at K80, at an extra 7.47-7.94 ms per query.
