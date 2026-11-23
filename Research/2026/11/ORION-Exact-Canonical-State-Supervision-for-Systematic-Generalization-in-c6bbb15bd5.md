---
title: "ORION: Exact Canonical-State Supervision for Systematic Generalization in Transformers"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27087"
tags: ["ORION", "长度外推", "深度外推"]
---

# ORION: Exact Canonical-State Supervision for Systematic Generalization in Transformers

ORION用辅助头监督规范执行状态，与RoPE组合在长度与深度外推上获得可加增益。

[阅读原文](https://arxiv.org/abs/2611.27087)

## 内容

arXiv:2611.27087v1 Announce Type: cross
Abstract: Autoregressive Transformers generally fail on out-of-distribution reasoning due to two primary reasons: positional corruption over long sequences and structural state drift across deep execution steps. We introduce ORION, a framework that supervises exact canonical execution states via auxiliary heads to anchor latent trajectories to valid computational manifolds. Across Folding, GridShift, and CLRS-30, a pre-registered 2 x 2 factorial shows that RoPE and ORION address orthogonal axes. RoPE recovers length extrapolation (59.8%), while ORION recovers depth extrapolation (66.7%). Moreover, their combination complementarily achieves strict additive gain in joint length-depth extrapolation, while either method alone offers near satisfactory results. Negative controls confirm that the gain depends strictly on exact canonical alignment; hashed state statistics fail to constrain depth extrapolation.
