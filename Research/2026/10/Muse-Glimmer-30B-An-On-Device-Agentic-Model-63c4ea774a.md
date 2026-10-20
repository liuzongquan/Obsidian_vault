---
title: "Muse Glimmer 30B: An On-Device Agentic Model"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 86
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24628"
tags: ["Muse Glimmer", "端侧智能体", "Apache 2.0"]
---

# Muse Glimmer 30B: An On-Device Agentic Model

发布开源30B端侧智能体模型Muse Glimmer，4bit量化单卡运行，工具使用与多步规划超越Gemma4-31B、Qwen3.6-27B。

[阅读原文](https://arxiv.org/abs/2610.24628)

## 内容

arXiv:2610.24628v1 Announce Type: cross
Abstract: We introduce Muse Glimmer, an open-source 30B parameter causal language model with perception encoder, purpose-built for autonomous agentic tasks on consumer hardware. Muse Glimmer integrates multi-step reasoning, reliable tool use and failure recovery into a single model that runs locally on consumer devices without requiring cloud infrastructure. The model accepts text and image inputs and produces text outputs, was trained on data from over a hundred languages, and is quantized to approximately 4-bit precision for efficient single-GPU inference. Muse Glimmer achieves state-of-the-art performance for its size class on agentic benchmarks, setting a new standard compared to the models of its size: Gemma4-31B and Qwen3.6-27B on tool use, multi-step planning, and agentic task completion. We release the model under the Apache 2.0 license to foster open-source development of capable, safe, local AI agents.
