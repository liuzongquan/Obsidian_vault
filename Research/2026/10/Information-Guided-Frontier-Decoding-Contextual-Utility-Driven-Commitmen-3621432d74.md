---
title: "Information-Guided Frontier Decoding: Contextual Utility-Driven Commitment in dMLLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.26641"
tags: ["IGFD", "扩散多模态", "解码策略"]
---

# Information-Guided Frontier Decoding: Contextual Utility-Driven Commitment in dMLLMs

提出信息引导前沿解码IGFD，免训练优先提交语义锚点，提升扩散多模态解码质量。

[阅读原文](https://arxiv.org/abs/2608.26641)

## 内容

arXiv:2608.26641v2 Announce Type: replace
Abstract: Decoding quality in diffusion multimodal language models (dMLLMs) depends heavily on the order in which masked tokens are committed. Existing confidence-based strategies prioritize locally easy tokens, but confidence does not necessarily reflect contextual usefulness. As a result, structurally easy tokens such as punctuation may be committed before informative semantic anchors, weakening context propagation and increasing error accumulation. We propose Information-Guided Frontier Decoding (IGFD), a training-free decoding strategy that ranks candidates using token confidence, neighborhood uncertainty, and structural commitment risk. IGFD encourages early commitment of reliable semantic anchors while delaying fragile structural tokens, improving contextual support during decoding. A dynamic candidate frontier further constrains token selection to locally expandable regions under the same decoding budget. The method requires no additional training, auxiliary models, or extra forward passes. Experiments across multimodal understanding, reasoning, grounding, and hallucination benchmarks show that IGFD consistently outperforms existing decoding strategies across the majority of benchmarks and diffusion MLLM backbones under identical decoding budgets.
