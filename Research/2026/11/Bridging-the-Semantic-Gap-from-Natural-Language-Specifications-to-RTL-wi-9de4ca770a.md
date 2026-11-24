---
title: "Bridging the Semantic Gap from Natural Language Specifications to RTL with Layered Formal Guidance"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30766"
tags: ["RTL生成", "形式化引导", "LLM"]
---

# Bridging the Semantic Gap from Natural Language Specifications to RTL with Layered Formal Guidance

以形式化属性作为自然语言到RTL的中间层，提升生成的功能正确性。

[阅读原文](https://arxiv.org/abs/2611.30766)

## 内容

arXiv:2611.30766v1 Announce Type: cross
Abstract: While large language models (LLMs) have shown promise in generating register-transfer level (RTL) code from natural-language specifications, their reliability remains limited on designs with complex control logic and temporal behavior. This stems from a fundamental semantic gap: high-level natural language often leaves implementation-critical details underspecified, forcing LLMs to infer unstated assumptions. This paper presents Layered Formal Guidance, a novel framework that bridges this semantic gap by using formal properties as an intermediate semantic layer between natural-language specifications and RTL generation. Our framework applies formal guidance across three layers: property-driven specification augmentation before generation, property-consistency checking after generation, and counterexample-guided refinement after checking. Experiments on RTLLM benchmarks and various open-source IP designs demonstrate that our framework achieves higher functional correctness and lower sampled output-trace diversity. Furthermore, we show that Layered Formal Guidance can flexibly augment both general-purpose LLMs and domain-specific models to substantially improve their generation reliability.
