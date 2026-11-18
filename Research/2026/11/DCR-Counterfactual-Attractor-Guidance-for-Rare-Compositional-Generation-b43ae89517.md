---
title: "DCR: Counterfactual Attractor Guidance for Rare Compositional Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.06512"
tags: ["DCR", "反事实吸引子", "稀有组合"]
---

# DCR: Counterfactual Attractor Guidance for Rare Compositional Generation

论文提出DCR无训练框架，构造反事实吸引子并投影排斥默认补全方向，提升雪地海滩等稀有组合生成保真度。

[阅读原文](https://arxiv.org/abs/2605.06512)

## 内容

arXiv:2605.06512v2 Announce Type: replace
Abstract: Diffusion models generate realistic visual content, yet often fail to produce rare but plausible compositions. When prompted with combinations that are valid but underrepresented in training data (such as a snowy beach or a rainbow at night), the generation process frequently collapses toward more common alternatives. We identify this failure mode as default completion bias, where denoising trajectories are implicitly attracted toward high-frequency semantic configurations. Existing guidance mechanisms do not explicitly model this competing tendency and therefore struggle to prevent such collapse. We introduce Default Completion Repulsion (DCR), a training-free framework that explicitly models and suppresses default completion behavior. DCR constructs a counterfactual attractor by relaxing the rare compositional factor while preserving surrounding semantics, inducing an alternative denoising trajectory reflecting the model's preferred completion. We define the discrepancy between target and attractor trajectories as a counterfactual drift, and propose a projection-based repulsion mechanism that removes guidance components aligned with this drift direction. This suppresses undesired frequent completions while preserving other semantic components. DCR operates entirely within the standard diffusion sampling process without retraining or architectural modification. Experiments on rare compositional prompts show that DCR improves compositional fidelity while maintaining visual quality. Our analysis further shows that generations from the attractor prompt alone closely match the baseline outputs, confirming that it captures the model's default completion.
