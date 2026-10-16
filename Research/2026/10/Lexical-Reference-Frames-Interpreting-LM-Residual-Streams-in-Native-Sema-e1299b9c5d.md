---
title: "Lexical Reference Frames: Interpreting LM Residual Streams in Native Semantics"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22169"
tags: ["LexFrame", "残差流可解释", "原生语义"]
---

# Lexical Reference Frames: Interpreting LM Residual Streams in Native Semantics

提出词法参考系LexFrame读取隐状态，首阶框架与模型输出差仅0.16 nats，远超固定透镜，并支持归因与引导。

[阅读原文](https://arxiv.org/abs/2610.22169)

## 内容

arXiv:2610.22169v1 Announce Type: new
Abstract: The vocabulary of a language model is its native semantics: the embedding and the unembedding fix the meaning of a state at the two ends of the residual stream. Between them, existing methods either reuse a fixed lens or treat the states as a point cloud, and neither reads a state the way the model does. We argue that every hidden state has a native reference frame, induced by the layers that read it next and adaptive to the context. Lexical reference frames approximate it by reading a state through the model's own remaining layers with a stated number of rounds of attention between positions and a typical attention output for the rest, without fitting to the model's output. No lens, with fixed directions per layer, can exceed the square root of the native frame's coherence, 0.30 and 0.35 at mid-depth of SmolLM3-3B and OLMo3-7B, whereas the first-order frame, LexFrame[1], reaches 0.97 and 0.97 and reads a state within 0.16 nats of the model's output. Its coefficients attribute predictions more faithfully than attribution patching, its lexical basis steers a prediction while sparing other tokens, and its confident readings would let an early exit skip 0.45 and 0.42 of the layers, where lenses skip almost none. In this way, lexical reference frames make every hidden state of the model readable, attributable and steerable.
