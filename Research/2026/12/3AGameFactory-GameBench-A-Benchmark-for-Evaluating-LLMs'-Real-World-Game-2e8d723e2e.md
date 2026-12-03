---
title: "3AGameFactory-GameBench: A Benchmark for Evaluating LLMs' Real-World Game Development Capabilities"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01413"
tags: ["GameBench", "游戏生成", "LLM评测"]
---

# 3AGameFactory-GameBench: A Benchmark for Evaluating LLMs' Real-World Game Development Capabilities

论文提出3AGameFactory-GameBench，按白盒构建、素材生成、试玩迭代三阶段评测LLM全流程造游戏能力。

[阅读原文](https://arxiv.org/abs/2612.01413)

## 内容

arXiv:2612.01413v2 Announce Type: replace
Abstract: Recent advances in large language models (LLMs) and multimodal generative models have made automated game creation increasingly promising. However, whether current systems can build a complete, complex game remains unclear, as the long production pipeline makes end-to-end evaluation difficult and existing benchmarks cover only short or narrowly scoped game-generation tasks. We present \textit{3AGameFactory-GameBench}, a full-cycle game benchmark and, to our knowledge, the first to evaluate the capability of current models to build games across the entire production pipeline. Rather than judging only the final outcome, 3AGameFactory-GameBench decomposes game production into three stages: white-box construction, standalone asset generation, and playtesting with refinement. This design enables stage-level diagnosis while retaining the final integrated game as the ultimate evaluation target. We construct multiple complex game-production cases that cover a wide range of assets and refinement tests, and evaluate LLM-based agents and state-of-the-art generative models at each stage. Our results show that current systems remain far from reliably producing complete games: reference consistency remains generally weak, while white-box quality varies substantially across models. Moreover, high-quality standalone assets do not guarantee successful integration into a playable game. We hope 3AGameFactory-GameBench provides a foundation for diagnosing bottlenecks and guiding future research on full-cycle game generation.
