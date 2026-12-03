---
title: "Beyond Correlation: Causality-Driven Visual Token Reduction for MLLMs via Counterfactual Intervention"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00058"
tags: ["CAPruner", "视觉token", "因果干预"]
---

# Beyond Correlation: Causality-Driven Visual Token Reduction for MLLMs via Counterfactual Intervention

提出CAPruner因果驱动视觉token缩减框架，用因果token重要性分数和梯度代理进行渐进剪枝，在LLaVA-1.5与Qwen2.5-VL上保持性能并降低推理延迟。

[阅读原文](https://arxiv.org/abs/2611.00058)

## 内容

arXiv:2611.00058v2 Announce Type: replace
Abstract: Multimodal Large Language Models (MLLMs) have achieved remarkable progress in multimodal understanding, but their practical deployment is still limited by the substantial computation introduced by excessive visual tokens. Visual token reduction offers an effective solution by removing redundant visual tokens during inference. However, attention- and feature-based correlation scores need not reflect how strongly a fixed model responds to perturbing each token. To address this issue, we propose \textbf{CAPruner}, a causality-driven visual token reduction framework that formulates token importance in terms of controlled model-internal interventions. We describe MLLM inference through a computational intervention model and introduce the Causal Token Importance Score (CTIS) as the absolute change in a scalar model response induced by zeroing an individual visual token at its original position while keeping other inputs fixed. To make this sensitivity-guided selection practical, we formulate an early-readout gradient-based importance proxy and refine it through a calibrated visual-text association correction. The resulting score is complemented by one-layer-lookahead hidden-state sensitivity estimates, enabling progressive pruning across transformer layers. Experiments across various MLLM architectures, such as LLaVA-1.5 and Qwen2.5-VL, show favorable performance retention under visual-token compression, together with reduced end-to-end inference latency compared with the unpruned backbone.
