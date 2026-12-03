---
title: "Optio-Audio-Jev: An Open, Truly Unified Interface for Audio Decisions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04027"
tags: ["Optio", "音频决策", "System One"]
---

# Optio-Audio-Jev: An Open, Truly Unified Interface for Audio Decisions

提出Optio统一音频决策读出接口，突破固定选项数限制并开源模型。

[阅读原文](https://arxiv.org/abs/2612.04027)

## 内容

arXiv:2612.04027v1 Announce Type: cross
Abstract: Audio models are increasingly asked for decisions rather than text: which of these labels fits the clip, is this the same speaker, how good is this recording. System One models such as Jev answer such questions in a single forward pass with calibrated probabilities, read from typed output heads, and Qwen-Audio-Jev brought this interface to audio. These heads are fixed in size: one weight row per option slot up to a hard maximum (64 choices in Qwen-Audio-Jev, 255 in Jev), and a separate head for each decision type. A slot is trained only if some training question has that many options, so accuracy falls towards chance as soon as a question offers more options than training did, and no question can go past the cap. We propose Optio, a unified readout in which nothing depends on the number of options. Each option in the prompt is followed by an [OPT] token, and the model scores it by matching that token's state against the decision state; yes/no questions become two options and ratings one option per level, so a single readout serves every decision type. With the same data and training as the Jev head, on Qwen2-Audio-7B and Qwen3-Omni-30B-A3B, Optio matches it in-domain, and its advantage grows with the number of options: trained on questions with at most 13 options, it keeps 86-90% accuracy on ESC-50 questions with 50 options, 46 of them never seen in training, where the Jev head falls to 22-24%, and still answers 73-81% of questions with 219 options, about 17 times more than in training and far past the Jev head's cap of 64. It also adapts to rating scales of other lengths and leaves the backbone's own text generation intact. Optio-Audio-Jev is, to our knowledge, the first open family of System One models for audio: we document every design choice with ablations and release the code, the models and a server that accepts the Jev request format.
