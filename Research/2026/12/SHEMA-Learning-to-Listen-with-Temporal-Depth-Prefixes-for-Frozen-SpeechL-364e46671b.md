---
title: "SHEMA: Learning to Listen with Temporal-Depth Prefixes for Frozen SpeechLLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03229"
tags: ["SHEMA", "SpeechLLM", "前缀调优"]
---

# SHEMA: Learning to Listen with Temporal-Depth Prefixes for Frozen SpeechLLMs

提出SHEMA以时深条件前缀引导冻结SpeechLLM的语音表征，优于参数匹配的编码器LoRA。

[阅读原文](https://arxiv.org/abs/2612.03229)

## 内容

arXiv:2612.03229v1 Announce Type: new
Abstract: Existing SpeechLLM adaptation methods primarily focus on improving language model reasoning, while largely overlooking how incoming speech is represented during streaming. We propose SHEMA, a listening-centric framework that steers intermediate speech representations through temporal-depth-conditioned prefixes. A lightweight prefix generator is trained solely with downstream response supervision, keeping both the speech encoder and LLM decoder frozen. Across two SpeechLLM backbones and three tasks, SHEMA consistently outperforms parameter-matched encoder LoRA, while achieving competitive performance with LLM-side LoRA in several settings. Representation analyses reveal multidimensional perturbations that remain distinguishable through the frozen LLM decoder. Inference-time interventions further confirm their functional importance, highlighting the effectiveness of steering how SpeechLLMs listen rather than modifying how they reason.
