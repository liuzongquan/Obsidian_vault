---
title: "VCR: Learning Valid Contextual Representation for Incomplete Wearable Signals"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.18837"
tags: ["VCR", "模态缺失", "可穿戴信号"]
---

# VCR: Learning Valid Contextual Representation for Incomplete Wearable Signals

用正交分词与缺失感知MoE处理可穿戴多模态缺失，只重建可推断的共享语义以减少幻觉。

[阅读原文](https://arxiv.org/abs/2605.18837)

## 内容

arXiv:2605.18837v2 Announce Type: replace-cross
Abstract: Wearable devices enable continuous health monitoring from multimodal signals, but real-world deployment is hindered by limited labeled data and pervasive sensor incompleteness. While large-scale self-supervised pretraining reduces label dependence, most existing methods assume full modality availability during downstream inference. Current approaches for handling modality missingness often reconstruct entire absent signals, which can encourage hallucinating modality-specific details that are not inferable from the observed sensor signals and degrade robustness. We propose VCR, a self-supervised framework that learns to extract valid representations robust to modality missingness. VCR employs an orthogonal tokenizer to enforce strict orthogonal disentanglement by rectifying latent manifolds and applying a geometric projection, separating each modality into shared semantics and modality-specific residuals. This design preserves complete information integrity while serving as a structural foundation for robust learning under modality missingness. The resulting tokens are processed by a missing-aware mixture-of-experts backbone that adapts to varying patterns of modality availability. By constraining the objective to reconstruct only the inferable shared components of missing modalities, VCR effectively mitigates hallucination-like completion of non-inferable modality-specific details. Across multiple health monitoring tasks, VCR consistently improves performance and robustness under full, single-missing, and multiple-missing modality settings compared with strong supervised and self-supervised baselines. Our code is available at https://github.com/yuxuanweng/VCR.
