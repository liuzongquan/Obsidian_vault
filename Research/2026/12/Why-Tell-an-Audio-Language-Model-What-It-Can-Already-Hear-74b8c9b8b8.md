---
title: "Why Tell an Audio Language Model What It Can Already Hear?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.07309"
tags: ["声学概念", "语音情感识别", "ALM"]
---

# Why Tell an Audio Language Model What It Can Already Hear?

在音频语言模型提示中加入六个无标注声学概念token，在两个情感语料上稳定提升召回。

[阅读原文](https://arxiv.org/abs/2606.07309)

## 内容

arXiv:2606.07309v2 Announce Type: replace-cross
Abstract: Reasoning over interpretable intermediate evidence has improved large language model (LLM) performance, but it remains unclear what reasoning should look like for audio language models (ALMs), where this evidence is continuous and acoustic. We study speech emotion recognition (SER) and propose to use interpretable acoustic concepts as such intermediate evidence. Before training ALMs to generate these concepts, we test their effectiveness in the oracle setting: six concept tokens (energy, pitch, brightness, dynamics, formants, and voice quality) derived label-free from eGeMAPS and appended to the prompt, with the audio input unchanged. Unlike prior work supplying acoustic descriptions to text-only LLMs, our ALMs also accept audio as input, letting us probe how textual and acoustic channels are integrated. Across FAU-Aibo and IEMOCAP, aligned tokens consistently improve unweighted average recall. Token-only interventions (shuffle, conflict, graded corruption) show that the gain is largely content-driven and degrades monotonically as token quality decreases, while perturbed-token conditions remain close to the audio-only baseline. This suggests that ALMs use symbolic acoustic evidence, but are not dominated by it, motivating models that generate such concepts themselves.
