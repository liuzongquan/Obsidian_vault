---
title: "FlowTool: Controlling Tool Parameter in Image Retouching via Flow Matching"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.35673"
tags: ["FlowTool", "图像修图", "流匹配"]
---

# FlowTool: Controlling Tool Parameter in Image Retouching via Flow Matching

FlowTool把工具参数生成建模为条件整流流，延迟降低至少50倍。

[阅读原文](https://arxiv.org/abs/2609.35673)

## 内容

arXiv:2609.35673v2 Announce Type: replace
Abstract: Tool-based image editing (image retouching) is commonly formulated with autoregressive multimodal large language models (MLLMs) that sequentially generate reasoning, tool selections, and parameter values. In this work, we present a novel approach to tool-based image editing by framing the task as a flow matching problem. We introduce FlowTool, a framework that directly models the distribution of high-quality tool parameters conditioned on the input image and user instruction using conditional rectified flow. FlowTool combines a vision-language model backbone for multimodal understanding with a Diffusion Transformer parameter generator that transforms Gaussian noise into an editing plan. We train FlowTool with a two-stage supervised flow-matching curriculum, followed by reward-based post-training. Across four benchmarks, FlowTool significantly outperforms specialized MLLM agents and remains competitive with proprietary MLLMs, while reducing latency by at least $50\times$ and using nearly half the memory of the evaluated local baselines. These results demonstrate that tool-based image editing can be effectively modeled as conditional generation over structured continuous editing parameters, without autoregressive reasoning.
