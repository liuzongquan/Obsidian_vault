---
title: "CHAIN: Calibrated LLM Forecasting via Causal-Temporal Hypergraph Inference"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.36689"
tags: ["CHAIN", "因果时序图", "概率校准"]
---

# CHAIN: Calibrated LLM Forecasting via Causal-Temporal Hypergraph Inference

提出CHAIN，将因果时序超图上的概率预测分解为证据加权、聚合与源融合三阶段缓解偏差，改善校准误差与Brier分数。

[阅读原文](https://arxiv.org/abs/2609.36689)

## 内容

arXiv:2609.36689v2 Announce Type: replace-cross
Abstract: Large language models have achieved significant progress in event forecasting, yet their probability outputs exhibit systematic calibration bias that varies heterogeneously across different domains and question types, undermining the trustworthiness of probabilistic outputs for decision-making under uncertainty. However, existing calibration methods typically correct probability outputs after prediction is complete, without modeling the structural sources of bias within the prediction process itself. To address this challenge, we decompose probabilistic prediction over causal-temporal hypergraphs into three stages, evidence weighting, evidence aggregation, and source fusion, and propose CHAIN, which designs stage-specific mechanisms to mitigate bias at each stage: (i) modulating the temporal decay function by causal topological distance, (ii) aggregating approximately independent causal chains via Noisy-OR after direction-aware deduplication, and (iii) driving adaptive fusion by causal coverage and directional balance. Experimental results on cross-domain forecasting benchmarks show CHAIN outperforms existing methods in expected calibration error, Brier score, and accuracy. Our project is available at https://github.com/QwenQKing/Chain.
