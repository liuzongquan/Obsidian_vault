---
title: "Muse Glimmer 30B: An On-Device Agentic Model"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24628"
tags: ["Muse Glimmer", "30B端侧模型", "Agentic"]
---

# Muse Glimmer 30B: An On-Device Agentic Model

论文发布开源 30B 参数端侧 Agent 模型 Muse Glimmer，支持文本与图像输入、4bit 量化单卡运行，在工具使用与多步规划上优于同规模模型。

[阅读原文](https://arxiv.org/abs/2610.24628)

## 内容

arXiv:2610.24628v2 Announce Type: replace-cross
Abstract: We introduce Muse Glimmer, an open-source 30B parameter causal language model with perception encoder, purpose-built for autonomous agentic tasks on consumer hardware. Muse Glimmer integrates multi-step reasoning, reliable tool use and failure recovery into a single model that runs locally on consumer devices without requiring cloud infrastructure. The model accepts text and image inputs and produces text outputs, was trained on data from over a hundred languages, and is quantized to approximately 4-bit precision for efficient single-GPU inference. Muse Glimmer achieves state-of-the-art performance for its size class on agentic benchmarks, setting a new standard compared to the models of its size: Gemma4-31B and Qwen3.6-27B on tool use, multi-step planning, and agentic task completion. We release the model under the Apache 2.0 license to foster open-source development of capable, safe, local AI agents.
