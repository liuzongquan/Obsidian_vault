---
title: "Executable Decision Circuits of Multimodal Large Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40389"
tags: ["决策电路", "MLLM加速", "FLOPs降95.9%"]
---

# Executable Decision Circuits of Multimodal Large Language Models

从MLLM中提取可执行决策电路，复现视觉决策并最多减少95.9%语言模型FLOPs。

[阅读原文](https://arxiv.org/abs/2611.40389)

## 内容

arXiv:2611.40389v1 Announce Type: new
Abstract: Multimodal large language models (MLLMs) typically execute their full computation even for discrete visual decisions. To investigate the computation that reproduces visual decisions and its internal structure, we extract standalone decision circuits from MLLMs. With the original model weights fixed, we selectively retain attention and MLP updates by token role and mean-ablate removed updates using precomputed role-wise means. To preserve image-dependent decisions, we additionally use the original model's responses to image interventions as a learning signal. Across five models and four benchmarks, the extracted circuits largely reproduce the original models' decisions on the target tasks while reducing language-model FLOPs by up to 95.9%. On Qwen3-VL-8B, for 16 decisions per image, the circuits accelerate language-model inference by up to 10.9x and end-to-end inference, including vision encoding, by up to 2.7x. Circuit analysis reveals that retained updates occupy different depths according to token role, while retained image-to-image reads vary across tasks and models. The same extracted circuits enable both analysis of the computational structure that reproduces visual decisions and practical inference acceleration.
