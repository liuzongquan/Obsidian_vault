---
title: "One Mean Log-Mel Vector per Phoneme: Simple and Fast Text Injection for Speech Recognition"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34623"
tags: ["文本注入", "log-mel", "低WER"]
---

# One Mean Log-Mel Vector per Phoneme: Simple and Fast Text Injection for Speech Recognition

用每音素平均log-mel查表替代TTS做文本注入，训练快1.8倍，LibriSpeech达1.36%WER。

[阅读原文](https://arxiv.org/abs/2610.34623)

## 内容

arXiv:2610.34623v1 Announce Type: cross
Abstract: Text injection trains speech recognition models on unpaired text alongside paired audio. We feed the speech encoder synthetic input derived from text so the whole model learns from it. Previously, we synthesized this input with a frozen text-to-speech (TTS) model. Here, a simple lookup table replaces the TTS model: a mean log-mel vector (or one-hot encoding) per phoneme, repeated for a random duration drawn from alignment statistics, with silence between words. Training is 1.8 times faster than with the neural TTS, achieving comparable word error rates. With an external language model, our system reaches 1.36 / 2.90 / 1.52 / 3.24 % WER on LibriSpeech {dev,test}-{clean,other}, to our knowledge state-of-the-art using only LibriSpeech paired data, text, and lexicon. We analyze components of synthetic input (durations, acoustic features), compare different HMM aligners, evaluate scaling on the 25 000 h Loquacious dataset, and show that full-encoder injection yields strong relative improvements compared to partial-encoder and decoder methods. The code of the whole pipeline behind every number in this paper is public: github.com/rwth-i6/returnn-experiments/tree/master/2026-text-injection
