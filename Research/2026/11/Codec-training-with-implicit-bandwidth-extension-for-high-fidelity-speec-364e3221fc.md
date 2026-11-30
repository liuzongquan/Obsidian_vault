---
title: "Codec training with implicit bandwidth extension for high fidelity speech synthesis"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36094"
tags: ["语音编解码", "带宽扩展", "语音合成"]
---

# Codec training with implicit bandwidth extension for high fidelity speech synthesis

提出输入端用低保真语音、输出高保真语音的编解码训练方法，隐式学习带宽扩展并达SOTA。

[阅读原文](https://arxiv.org/abs/2611.36094)

## 内容

arXiv:2611.36094v1 Announce Type: cross
Abstract: Many modern state-of-the-art speech synthesis systems are based on two independently-trained components: 1) a neural codec, 2) an LLM-like model which predicts codec codes given the text to be generated. Whilst effective on lower fidelity speech, to achieve highly natural high fidelity speech we need to scale the approach to output high fidelity waveforms. The standard approach is to provide the target waveform at the input to the codec model during training, relying on the model to learn codes that reconstruct speech well and are predictable by downstream models. Instead, we propose a codec approach which trains on lower fidelity speech at the input and outputs high fidelity speech. This requires the model to implicitly learn the task of bandwidth extension (BWE). The proposed approach is demonstrated to outperform the standard approach for speech synthesis and achieves state-of-the-art BWE performance without requiring additional components.
