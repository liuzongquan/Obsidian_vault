---
title: "BiG-SURE - Bipartite Graph for Semantic Uncertainty and Reliability Estimation of LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.30646"
tags: ["BiG-SURE", "不确定性估计", "黑盒模型"]
---

# BiG-SURE - Bipartite Graph for Semantic Uncertainty and Reliability Estimation of LLMs

提出基于跨温度语义一致性的BiG-SURE黑盒不确定性估计器，用锚点-探针二部图提升弃答AUROC。

[阅读原文](https://arxiv.org/abs/2608.30646)

## 内容

arXiv:2608.30646v3 Announce Type: replace-cross
Abstract: Reliable uncertainty estimation is a crucial requirement for deploying large language models (LLMs) and vision-language models (VLMs) in safety-critical settings, especially when the model parameters are not accessible (black-box). We propose BiG-SURE, an uncertainty estimator based on cross-temperature semantic agreement. The method samples low-temperature responses as stable semantic anchors and high-temperature responses as probes under meaning-preserving input transformations. It then constructs an anchor-probe Bipartite Graph (BiG) using NLI-based entailment scores and defines confidence through the normalized squared spectral energy of this matrix, with uncertainty given by its complement. This bipartite graph-based Semantic Uncertainty and Reliability Estimation (SURE) score measures whether high-temperature probes remain semantically aligned with the model's stable low-temperature belief or not. We evaluate BiG-SURE on text QA, multilingual QA, and multimodal QA tasks across multiple model families. In these experiments, BiG-SURE improves average abstention AUROC over prior black-box uncertainty estimators, while remaining simple, unsupervised, and applicable to black-box model settings.
