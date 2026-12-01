---
title: "Time in the Residual Stream: How Language Models Encode Temporal Horizon"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37970"
tags: ["时间视野", "残差流", "可解释性"]
---

# Time in the Residual Stream: How Language Models Encode Temporal Horizon

研究7个LLM的时间视野表征，发现各层近似对数线性编码，并分析几何性质与引导路径。

[阅读原文](https://arxiv.org/abs/2611.37970)

## 内容

arXiv:2611.37970v1 Announce Type: cross
Abstract: Temporal Horizon understanding is crucial for Large Language Models (LLMs) to be able to execute temporal reasoning and planning tasks. However, its representational understanding remains fairly underexplored. We study temporal horizon representations in seven LLMs (1.7B to 14B parameters) spanning four architecture families, comparing both within- and across-family behavior. Projecting graded-horizon representations onto probe-derived temporal directions, we find that horizon is encoded approximately log-linearly at every depth (mean $R^2 > 0.90$ across models), a pattern analogous to the Weber-Fechner law of psychophysics. Geometric properties of these representations such as tortuosity, Centered Kernel Alignment and Betti numbers reveal consistent patterns which indicate progressive changes in temporal horizon geometry as the depth of the model increases. Finally, comparing linear and manifold steering paths by Bhattacharyya energy, we find the two are indistinguishable at most depths, indicating that the simpler linear intervention loses little naturalness relative to manifold-based steering.
