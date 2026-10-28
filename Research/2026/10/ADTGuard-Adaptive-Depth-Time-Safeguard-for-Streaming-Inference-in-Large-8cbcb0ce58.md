---
title: "ADTGuard: Adaptive Depth-Time Safeguard for Streaming Inference in Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36574"
tags: ["ADTGuard", "流式安全", "护栏"]
---

# ADTGuard: Adaptive Depth-Time Safeguard for Streaming Inference in Large Language Models

提出逐token放行前的流式安全护栏，跨深度与时间融合安全证据，仅需1600万可训练参数。

[阅读原文](https://arxiv.org/abs/2610.36574)

## 内容

arXiv:2610.36574v1 Announce Type: new
Abstract: Large Language Models (LLMs) can generate fluent responses to diverse user requests, yet streaming may expose users to harmful content before generation is complete. Existing guardrails face two limitations in this setting. First, post-hoc moderation at response or chunk boundaries delays intervention, risking harmful exposure when content is released before verification. Second, even with token-level detection, coarse response-level supervision does not specify when harmful content begins, while fixed-layer readouts may miss relevant safety signals at other depths. To address these limitations, we introduce ADTGuard, which checks each token before release, progressively refines token-level training targets, and adapts layer selection to the current prefix. ADTGuard models risk across depth and time through Depth-Time Safety Dynamics (DTSD), which integrates safety evidence across layers at each token and uses it to guide risk accumulation over successive tokens. To adapt the choice of observation layers to the current prefix, we propose the Causal Depth Router (CDR). With only response-level labels available, we further develop Risk-Onset Target Refinement (RTR) to progressively construct token-level training targets for both components. Through extensive experiments across multiple safety benchmarks, we demonstrate that ADTGuard consistently achieves strong streaming detection performance, matching or surpassing state-of-the-art safeguards while requiring only 16M trainable parameters and maintaining competitive per-token latency.
