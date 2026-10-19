---
title: "TimpaTeks: Automatic In-place Text Sequence Modification via Diffusion Language Model Steering"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.08408"
tags: ["TimpaTeks", "扩散语言模型", "激活引导"]
---

# TimpaTeks: Automatic In-place Text Sequence Modification via Diffusion Language Model Steering

将激活引导扩展到扩散语言模型，实现原地文本概念改写，同时降低困惑度并保持原句结构。

[阅读原文](https://arxiv.org/abs/2606.08408)

## 内容

arXiv:2606.08408v2 Announce Type: replace
Abstract: We extend activation steering to diffusion language models (DLMs) and study a novel problem that arose due to the inference mechanism of DLMs: Modifying a text in-place to manifest a different concept. We propose TimpaTeks, an automatic in-place text modification mechanism using DLMs. Experiments on IMDB movie reviews (sentiment) and a synthetic Cats and Dogs Dataset (arbitrary, more unconventional concept steering) show that TimpaTeks provides a feasible novel mechanism to steer diffusion language model outputs in-place. TimpaTeks enables in-place modification while simultaneously lowers sentence perplexity and retaining the original sentence structre without the need of instruction tuned models. TimpaTeks is also computationally cheaper than prompt-based DLM steering, as it performs denoising in-place rather than constructing an additional prompt-conditioned output sequence.
