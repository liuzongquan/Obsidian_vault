---
title: "Geometry-Adaptive Explainer for Faithful Dictionary-Based Interpretability under Distribution Shift"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.21849"
tags: ["GAE", "字典解释器", "分布偏移"]
---

# Geometry-Adaptive Explainer for Faithful Dictionary-Based Interpretability under Distribution Shift

提出几何自适应解释器GAE，在分布偏移下重对齐字典解释器，提升因果忠实性。

[阅读原文](https://arxiv.org/abs/2605.21849)

## 内容

arXiv:2605.21849v2 Announce Type: replace-cross
Abstract: Mechanistic interpretability aims to explain a model's behavior by identifying causally responsible internal structures. Dictionary-based explainers such as sparse autoencoders and transcoders are a primary tool, but their faithfulness under out-of-distribution (OOD) shift has received little systematic attention. We show that distribution shift rotates the subspace that the model actively uses, misaligning the explainer's dictionary trained on in-distribution (ID) activations. We formalize this misalignment as the faithfulness gap, a geometric distance between the ID dictionary and the OOD-active subspace, and show that it bounds excess OOD projection loss. To reduce this gap, we propose the Geometry-Adaptive Explainer (GAE), which realigns the dictionary with the OOD-active subspace while preserving the original sparse feature activations. This requires only unlabeled OOD activations and no gradient updates. For the adapted dictionary, we also bound the excess projection loss caused by any remaining faithfulness gap. Empirically, GAE even matches or surpasses all training-based baselines in causal faithfulness across multiple models and OOD settings.
