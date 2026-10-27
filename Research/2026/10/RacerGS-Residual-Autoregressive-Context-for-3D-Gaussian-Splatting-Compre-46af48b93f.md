---
title: "RacerGS: Residual-Autoregressive Context for 3D Gaussian Splatting Compression"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34263"
tags: ["RacerGS", "3DGS压缩", "自回归熵模型"]
---

# RacerGS: Residual-Autoregressive Context for 3D Gaussian Splatting Compression

用哈希投影与FiLM调制自回归GRU上下文建模锚点特征，较原始3DGS压缩超150倍且画质相当。

[阅读原文](https://arxiv.org/abs/2610.34263)

## 内容

arXiv:2610.34263v1 Announce Type: new
Abstract: 3D Gaussian Splatting (3DGS) has emerged as a promising approach for fast, high-quality novel-view rendering. However, its large parameter size remains a bottleneck for storage and transmission. We propose RacerGS, a compact 3DGS compression framework that achieves scene reconstruction at significantly reduced storage sizes with preserved fidelity. To obtain compact and spatially coherent features, we design a hash projection model that projects the anchor hash encodings into compact context features. Additionally, we introduce a FiLM-modulated autoregressive GRU context model that utilizes causal dependencies among anchor feature groups and uses recurrent hidden states to refine entropy-model parameters, improving bitrate efficiency. Furthermore, we adaptively entropy-code quantized anchor-attribute residuals relative to their context-predicted means, leveraging spatial consistency to reduce symbol entropy. Overall, RacerGS achieves more than 150x compression over vanilla 3DGS and 28x over Scaffold-GS, while providing comparable rendering quality. Extensive experiments across five datasets demonstrate that RacerGS outperforms prior 3DGS compression methods in both storage reduction and rate-distortion performance.
