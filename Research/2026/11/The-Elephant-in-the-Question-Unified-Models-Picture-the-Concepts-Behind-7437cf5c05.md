---
title: "The Elephant in the Question: Unified Models Picture the Concepts Behind Their Answers"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24793"
tags: ["V-lens", "统一多模态", "隐状态可视化"]
---

# The Elephant in the Question: Unified Models Picture the Concepts Behind Their Answers

提出V-lens，用统一多模态模型的图像生成器可视化指定token隐状态，lens tuning把代词指代可视化正确率提至86-94%。

[阅读原文](https://arxiv.org/abs/2611.24793)

## 内容

arXiv:2611.24793v1 Announce Type: cross
Abstract: Visualizing intermediate representations could help us inspect the reasoning steps underlying a model output. Unified multimodal models offer this opportunity by combining understanding and generation in one architecture. Their image generators can access representations formed while processing text. We introduce the V-lens, which uses this connection to visualize a chosen token's hidden state without training a decoder. Across four diffusion-based and two purely autoregressive unified models, the resulting images reveal key intermediate concepts that connect a question to its answer even when the concepts are never named explicitly. Controlled tests show how this content changes with context, token position, and depth. We then introduce lens tuning, which supervises selected hidden states with pictures through the V-lens. Across BAGEL, SenseNova-U1, and HunyuanImage-3.0, the rate of correct visualizations of pronoun referents rises from 2-11% to 86-94%. Surprisingly, such visual supervision also improves text answers without supervising the answer tokens directly. Code is available at https://github.com/multimodal-ai-lab/V-lens.
