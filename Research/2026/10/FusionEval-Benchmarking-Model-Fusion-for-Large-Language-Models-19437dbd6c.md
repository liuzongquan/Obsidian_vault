---
title: "FusionEval: Benchmarking Model Fusion for Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-24T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30162"
tags: ["FusionEval", "模型融合", "基准测试"]
---

# FusionEval: Benchmarking Model Fusion for Large Language Models

论文提出 FusionEval 基准，系统评估 LLM 模型融合的能力保留与计算成本。

[阅读原文](https://arxiv.org/abs/2610.30162)

## 内容

arXiv:2610.30162v1 Announce Type: new
Abstract: Model fusion aims to integrate the capabilities of multi-expert models into a single model. Existing evaluations offer limited coverage of reasoning with long chains of thought and tool use, while strong average performance can mask substantial losses in individual expert capabilities. We introduce FusionEval, a benchmark that provides controlled expert pools, integrates fusion methods with and without additional training, and offers a unified evaluation suite. The pools contain domain experts independently trained from Qwen3 and Llama base models across math, code, science, instruction following, and tool use. The suite evaluates capability retention and computational cost on eight public benchmarks under comparable data access rules, reporting normalized average and worst performance, runtime, and peak GPU memory usage. Extensive experiments show that training-free methods preserve reasoning performance but substantially degrade tool use at both model scales. In contrast, MOPD preserves tool use and achieves a more balanced capability profile, but requires additional data preparation, inference, and training. Jointly retaining reasoning, instruction following, and tool use at low computational cost remains a challenge. We hope FusionEval supports future research on efficient model fusion that jointly preserves expert capabilities. Our code is available at https://github.com/Baicaihaochi/FusionEval\_Benchmark.
