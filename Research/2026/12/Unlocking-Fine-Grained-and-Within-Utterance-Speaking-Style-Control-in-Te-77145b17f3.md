---
title: "Unlocking Fine-Grained and Within-Utterance Speaking Style Control in Text-to-Speech Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.27376"
tags: ["TTS", "说话风格控制", "句内切换"]
---

# Unlocking Fine-Grained and Within-Utterance Speaking Style Control in Text-to-Speech Models

提出免训练的TTS推理时方法，实现话语间风格插值与句内时变过渡，性别转换成功率99-100%。

[阅读原文](https://arxiv.org/abs/2605.27376)

## 内容

arXiv:2605.27376v2 Announce Type: replace-cross
Abstract: Modern text-to-speech (TTS) models enable natural-language-driven style control but often provide limited fine-grained control and apply a single global style per utterance. We propose training-free inference-time methods for continuous inter-utterance interpolation and time-varying intra-utterance transitions. For inter-utterance control, we interpolate direction vectors between contrastive style prompts in the embedding space. For intra-utterance control, we identify an early-token attention bias that causes the initial audio realization to dominate subsequent generation and mitigate it using KV-cache swapping and sliding-window attention masking. Experiments demonstrate 99-100% gender conversion success, up to 36 Hz pitch variation, and up to 1.6 syllables-per-second speed change. Specifically, our intra-utterance transition maintains speaker similarity of 0.81-0.91 and achieves perceptual smoothness scores of 3.48-4.48.
