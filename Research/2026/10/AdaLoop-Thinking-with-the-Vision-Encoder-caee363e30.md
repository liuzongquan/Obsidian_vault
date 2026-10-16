---
title: "AdaLoop: Thinking with the Vision Encoder"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21323"
tags: ["AdaLoop", "视觉编码器", "问题条件递归"]
---

# AdaLoop: Thinking with the Vision Encoder

论文提出AdaLoop，让视觉编码器按问题迭代计算，在六个VisRO任务上优于单次基线。

[阅读原文](https://arxiv.org/abs/2610.21323)

## 内容

arXiv:2610.21323v1 Announce Type: new
Abstract: Most vision-language models (VLMs) treat the vision encoder as a static feature extractor: it encodes an image once, independently of the question, and leaves subsequent reasoning to the language model. Yet different questions may require different visual operations and processing depths. We present AdaLoop, a framework for question-conditioned visual recurrence in VLMs. AdaLoop adapts visual computation to the question and reuses the encoder's transformations across multiple iterations, with the pretrained vision weights frozen. We also introduce VisRO, a procedural dataset and generation pipeline for training and evaluating vision-centric reasoning. On six VisRO tasks, AdaLoop outperforms standard fine-tuning and question-conditioned single-pass baselines with matched training data and optimizer updates. These gains hold across three VLM families on both in-distribution and out-of-distribution examples. Our findings suggest that pretrained vision encoders can contribute to reasoning through task-directed, iterative visual computation.
