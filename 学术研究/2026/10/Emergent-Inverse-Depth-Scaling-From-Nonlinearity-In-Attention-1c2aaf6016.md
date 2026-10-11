---
title: "Emergent Inverse-Depth Scaling From Nonlinearity In Attention"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 82
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11063"
tags: ["逆深度缩放", "非线性注意力", "缩放律"]
---

# Emergent Inverse-Depth Scaling From Nonlinearity In Attention

研究表明非线性注意力带来损失的逆深度衰减，注意力可并行学习强弱谱方向，解释深度缩放机制。

[阅读原文](https://arxiv.org/abs/2610.11063)

## 内容

arXiv:2610.11063v1 Announce Type: cross
Abstract: Scaling laws describe power-law improvements in model performance with dataset size and parameter count, yet their underlying mechanisms are not fully understood. To explain the parameter count scaling, existing theory posits power-law scaling with model depth. In linear-attention models, this scaling is tied to a power-law data spectrum: unable to selectively attend to relevant tokens, these models learn according to global spectral strength, with stronger directions learned before weaker ones. Large language models, however, can be strongly nonlinear. Here, we show that nonlinear attention yields inverse-depth decay of loss across all tested data spectra. Nonlinearity enables attention to focus selectively on relevant tokens, allowing strong and weak spectral directions to be learned in parallel. Similar focusing across layers motivates a connection to the central limit theorem: shared error across layers sets the loss plateau, while aggregation turns layer-specific differences into continued gains with depth. Our findings suggest that depth scaling may arise from nonlinearity in attention, which allows large language models to focus locally and may make the global covariance structure less relevant.
