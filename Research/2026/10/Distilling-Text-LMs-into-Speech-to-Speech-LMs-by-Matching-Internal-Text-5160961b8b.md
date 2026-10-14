---
title: "Distilling Text LMs into Speech-to-Speech LMs by Matching Internal Text Predictions"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17461"
tags: ["语音到语音", "文本LM蒸馏", "内部文本预测"]
---

# Distilling Text LMs into Speech-to-Speech LMs by Matching Internal Text Predictions

首次将文本LM蒸馏用于语音到语音LM，通过内部文本接口提升生成困惑度和事实表现。

[阅读原文](https://arxiv.org/abs/2610.17461)

## 内容

arXiv:2610.17461v1 Announce Type: new
Abstract: Text language models (LMs) acquire broad linguistic and factual capabilities through large-scale pretraining, while comparable capabilities remain difficult to learn from speech alone. Recent work has shown that knowledge distillation from pretrained text LMs offers a promising way to transfer their linguistic and factual capabilities to speech models. However, existing distillation approaches have largely focused on speech-input, text-output models. This idea has yet to be explored for {\it speech-to-speech} models, which operate on both speech input and speech output. In this work we introduce a speech-to-speech pretraining method that creates an internal text interface for knowledge transfer while preserving the speech-only input and output. The model first consumes speech context without its transcription, switches to text prediction, and then uses the predicted text to lead future speech generation word by word. It also provides an interface for knowledge distillation: the internal text predictions can be directly distilled from the base text LM. To the best of our knowledge, this is the first application of text LM distillation to a speech-to-speech LM. Under matched training conditions, the proposed sequence construction substantially improves the generative perplexity of spoken continuations over speech-only and interleaved speech-text models, approaching the performance of a text-leading inner-monologue model with external ASR prompt transcription. More importantly, distillation improves factual performance under both text and speech evaluation, indicating better retention of knowledge from the base text language model.
