---
title: "AdaLoop: Thinking with the Vision Encoder"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.21323"
tags: ["AdaLoop", "视觉编码器", "VLM循环"]
---

# AdaLoop: Thinking with the Vision Encoder

提出AdaLoop让视觉编码器按问题迭代计算，在VisRO六项任务上优于微调与单次基线。

[阅读原文](https://arxiv.org/abs/2610.21323)

## 内容

arXiv:2610.21323v2 Announce Type: replace
Abstract: Most vision-language models (VLMs) treat the vision encoder as a static feature extractor: it encodes an image once, independently of the question, and leaves subsequent reasoning to the language model. Yet different questions may require different visual operations and processing depths. We present AdaLoop, a framework for question-conditioned visual recurrence in VLMs. AdaLoop adapts visual computation to the question and reuses the encoder's transformations across multiple iterations, with the pretrained vision weights frozen. We also introduce VisRO, a procedural dataset and generation pipeline for training and evaluating vision-centric reasoning. On six VisRO tasks, AdaLoop outperforms standard fine-tuning and question-conditioned single-pass baselines with matched training data and optimizer updates. These gains hold across three VLM families on both in-distribution and out-of-distribution examples. Our findings suggest that pretrained vision encoders can contribute to reasoning through task-directed, iterative visual computation.
