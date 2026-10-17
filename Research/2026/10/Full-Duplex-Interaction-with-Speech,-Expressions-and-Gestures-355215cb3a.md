---
title: "Full-Duplex Interaction with Speech, Expressions and Gestures"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21452"
tags: ["ELLSA 2", "全双工对话", "手势生成"]
---

# Full-Duplex Interaction with Speech, Expressions and Gestures

提出端到端全双工对话模型ELLSA 2，联合优化语音交互与流式手势表情生成并引入语义模板引导。

[阅读原文](https://arxiv.org/abs/2610.21452)

## 内容

arXiv:2610.21452v1 Announce Type: cross
Abstract: Human face-to-face conversation requires coordinating speech, gestures and expressions across both speaking and listening. We present ELLSA 2, an end-to-end full-duplex dialogue model that jointly optimizes speech interaction and streaming gesture-expression generation. An autoregressive, chunk-wise synthesizer combines pretrained acoustic features with distinct listening and speaking hidden states from the dialogue backbone and speech synthesizer, enabling continuous non-verbal generation even when the model is verbally silent. To translate dialogue understanding into vivid semantic gestures, we introduce contextual semantic calls and template guidance, separating whether to invoke an available semantic gesture from how to realize it. We also establish a curated data and evaluation pipeline for dialog-aware co-speech gesture generation and investigate reference-based multimodal large language models (MLLMs) as automatic judges. Experiments show that ELLSA 2 remains highly competitive with open-source full-duplex speech interaction models and outperforms cascaded baselines across dialog-aware gesture and expression metrics. Semantic template guidance further significantly improves semantic gesture quality. Strong system-level correlations with human judgments support these reference-based scores as useful preliminary metrics for full-duplex and semantic gesture assessment. Together, these results advance dialogue modeling from spoken responses toward coordinated multimodal interaction.
