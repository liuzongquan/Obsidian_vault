---
title: "Differential Unfolding: Efficient Reconstruction for Video Snapshot Compressive Imaging"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.24153"
tags: ["Differential Unfolding", "视频SCI", "轻量重建"]
---

# Differential Unfolding: Efficient Reconstruction for Video Snapshot Compressive Imaging

提出差分展开异构框架，按周期调度重轻阶段，以更少参数和FLOPs实现视频SCI重建。

[阅读原文](https://arxiv.org/abs/2606.24153)

## 内容

arXiv:2606.24153v2 Announce Type: replace
Abstract: Although Deep Unfolding Networks (DUNs) are predominant in Video Snapshot Compressive Imaging (SCI), they are still limited by a uniform design philosophy. The existing approaches stack high-complexity priors with the same structure repeatedly, neglecting the fact that the optimization paths gradually converge to a nearly static state. As a consequence, representation stagnation occurs, and much computational cost is wasted on small feature updates. To solve this inefficiency, we propose Differential Unfolding (DU), a heterogeneous framework that substitutes repeated work with a periodic schedule of heavy and lightweight stages. The core of DU is the Differential Evolutionary Framework (DEF), which divides the unfolding procedure into two complementary roles: structural anchoring and differential evolution. In this method, high-parameter general stages are used sparsely to form high-fidelity feature foundations. On the other hand, lightweight differential stages use a Differential Representation Prior (DRP) to pass on and refine these foundational features by a differential mechanism. By integrating Differential Representation Attention (DRA) for evolving attention maps and a Differential Modulated FFN (DM-FFN) for feature rectification, DRP effectively models cross-stage variations with minimal overhead. By concentrating high-capacity computation on the sparsely-scheduled general stages and delegating incremental refinement to the lightweight differential stages, DU achieves a superior trade-off between accuracy and efficiency. Extensive experiments show that DU-9stg achieves state-of-the-art reconstruction quality, while DU-5stg surpasses all compared methods with the fewest parameters and FLOPs; compared with the unfolding method DADUN, DU-9stg needs about half the parameters and a quarter of the FLOPs. Code: https://github.com/Muyuan-Zhang/DU
