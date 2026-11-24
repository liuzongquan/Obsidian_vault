---
title: "LM2 Compiling a Language Model into Another Model Weights"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29577"
tags: ["LM2", "模型编译", "故事生成"]
---

# LM2 Compiling a Language Model into Another Model Weights

LM2将故事生成器编译进更大对话模型权重，主机token需求大降但预测质量下降。

[阅读原文](https://arxiv.org/abs/2611.29577)

## 内容

arXiv:2611.29577v1 Announce Type: new
Abstract: Deploying a conversational model and a specialist together could avoid maintaining a separate specialist service. We present LM2, which embeds a trained story generator into a larger conversational model. The larger model handles the conversation and invokes the generator for story requests. We constrain the generator arithmetic during training so its calculations can be compiled directly into added model layers. We compare this approach with QwenPU, which executes the stories260K language model on an embedded processor. LM2 requires one host token per generated character, compared with approximately 25,000 for QwenPU. However, its story generator predicts held out text less well, i.e. 1.145 bits per character versus 0.894 for stories260K, where lower is better. The Qwen3.5, 0.8B implementation occupies 18.1 GB and generates the same characters as a standalone integer implementation of the inner model in the tested runs. These results illustrate a tradeoff between host-token cost and text-prediction performance.
