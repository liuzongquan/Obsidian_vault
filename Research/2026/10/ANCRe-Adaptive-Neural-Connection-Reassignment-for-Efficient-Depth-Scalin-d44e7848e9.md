---
title: "ANCRe: Adaptive Neural Connection Reassignment for Efficient Depth Scaling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.09009"
tags: ["ANCRe", "残差连接", "深度缩放"]
---

# ANCRe: Adaptive Neural Connection Reassignment for Efficient Depth Scaling

提出自适应神经连接重分配ANCRe，可学习残差连接布局，在LLM、扩散模型与ResNet预训练上加速收敛并提升深度利用效率。

[阅读原文](https://arxiv.org/abs/2602.09009)

## 内容

arXiv:2602.09009v4 Announce Type: replace-cross
Abstract: Scaling network depth has been a central driver behind the success of modern foundation models, yet recent investigations suggest that deep layers are often underutilized. This paper revisits the default mechanism for deepening neural networks, namely residual connections, from an optimization perspective. Rigorous analysis proves that the layout of residual connections can fundamentally shape convergence behavior, and even induces an exponential gap in convergence rates. Prompted by this insight, we introduce adaptive neural connection reassignment (ANCRe), a principled and lightweight framework that parameterizes and learns residual connectivities from the data. ANCRe adaptively reassigns residual connections with negligible computational and memory overhead ($<1\%$), while enabling more effective utilization of network depth. Extensive numerical tests across pre-training of large language models, diffusion models, and deep ResNets demonstrate consistently accelerated convergence, boosted performance, and enhanced depth efficiency over conventional residual connections.
