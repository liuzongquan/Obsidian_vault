---
title: "GSLM2: Multi-Stream Speech Representation Learning and Generative Spoken Language Modeling"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 85
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01143"
tags: ["GSLM2", "语音语言模型", "多流表示"]
---

# GSLM2: Multi-Stream Speech Representation Learning and Generative Spoken Language Modeling

Meta发布GSLM2多流语音语言模型，规模达6M小时与6.5B参数，显著缩小语音与文本模型差距并开源。

[阅读原文](https://arxiv.org/abs/2611.01143)

## 内容

arXiv:2611.01143v1 Announce Type: new
Abstract: Generative spoken language models (SLMs) offer a route to learning linguistic structure purely from speech, yet they lag far behind text-based models in both capability and data scaling efficiency. We identify two bottlenecks underlying this gap: the limited linguistic quality of existing speech units and the reliance on a single stream of discrete units to represent speech. Multiple codebooks are widely used to encode acoustic features but rarely to represent speech semantics. We present GSLM2, which learns and models complementary properties of speech at multiple levels of abstraction. Its encoder, SpidR 2.0, uses self-supervised learning with differentiable prediction heads to induce high-quality discrete units at multiple levels. A multi-stream SLM then jointly models these units using a shared temporal backbone, stream-specific predictors, and an autoregressive head that captures cross-stream dependencies. Across training data sizes and model scales, up to 6M hours and 6.5B parameters, GSLM2 consistently improves linguistic competence while scaling more efficiently with data. As a result, it substantially narrows the gap between spoken and text-based LMs; across read and conversational speech domains, we shrink the gap by about two orders of magnitude on sWuggy, sBLIMP, and tSC, while also outperforming competitive speech-text systems on all three tasks. We open-source the training code and model checkpoints at https://github.com/facebookresearch/gslm2.
