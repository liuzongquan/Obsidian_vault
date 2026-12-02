---
title: "Depth-Wise Reasoning Trajectory Alignment for Extending Large Language Models to Speech"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01443"
tags: ["语音语言模型", "推理轨迹", "模态对齐"]
---

# Depth-Wise Reasoning Trajectory Alignment for Extending Large Language Models to Speech

提出深度推理轨迹对齐，将LLM文本条件轨迹监督SLM语音轨迹，缓解文本能力退化。

[阅读原文](https://arxiv.org/abs/2612.01443)

## 内容

arXiv:2612.01443v1 Announce Type: cross
Abstract: Leveraging large language models (LLMs) as backbones and extending them to speech is a common way to develop speech language models (SLMs), yet effectively transferring the capabilities of LLMs to SLMs remains challenging. To address this issue, we first define the layer-wise evolution of hidden representations as the depth-wise reasoning trajectory, which characterizes how models transform and understand inputs in the hidden space. We then propose to align such trajectories between LLMs and SLMs to reduce the modality gap. Specifically, we construct equivalent textual and speech inputs and obtain text-conditioned reasoning trajectories from LLMs, which are then used to supervise the learning of speech-conditioned reasoning trajectories in SLMs, encouraging SLMs to process speech in a manner analogous to how LLMs process text. Experiments on multiple benchmarks show that our method effectively extends LLMs to the speech modality while alleviating the degradation of text capabilities.
