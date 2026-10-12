---
title: "An Input-Dependent Readout Phase for Resonant Sequence Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12496"
tags: ["ResonatorLM", "输入依赖读出", "长上下文"]
---

# An Input-Dependent Readout Phase for Resonant Sequence Models

将谐振序列模型读出相位改为输入依赖，参数仅增0.2%，训练256测试1024时困惑度从12.81降至3.76。

[阅读原文](https://arxiv.org/abs/2610.12496)

## 内容

arXiv:2610.12496v1 Announce Type: cross
Abstract: Sequence models with a fixed-size state avoid the quadratic cost of attention, but face a design choice. An input-dependent state transition gives content-dependent memory at the cost of FFT-based training, while a fixed transition keeps the O(T log T) convolutional path but reads memory the same way for every input. ResonatorLM, a recent model of the second kind, reads a bank of damped complex oscillators through a fixed learned phase per head. We make that readout phase a function of the current token, which adds input dependence to the read only, keeps the convolution exact, and costs 0.2 percent more parameters. An analysis of the untrained bank shows that phase does encode elapsed time, but an ordinary token falls below the background within 2-8 steps and no choice of damping extends linear reconstruction beyond about 16 tokens. In 6M-parameter character-level models on WikiText-2, the input-dependent phase matches the original at the training length and removes its failure beyond it: trained on 256 tokens and tested on 1024, perplexity falls from 12.81 to 3.76. We trace the failure to long-memory heads that accumulate more history than training exposed them to. The learned phase tracks the current character rather than distance and does not improve retrieval.
