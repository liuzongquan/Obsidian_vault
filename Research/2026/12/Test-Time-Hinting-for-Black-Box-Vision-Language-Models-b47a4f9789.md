---
title: "Test-Time Hinting for Black-Box Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.16410"
tags: ["测试时提示", "黑盒VLM", "VQA"]
---

# Test-Time Hinting for Black-Box Vision-Language Models

提出Test-Time Hinting，用轻量提示生成器为黑盒VLM写短提示指向相关视觉证据，单次调用提升多个闭源VLM在VQA基准的准确率。

[阅读原文](https://arxiv.org/abs/2605.16410)

## 内容

arXiv:2605.16410v3 Announce Type: replace
Abstract: Test-time scaling (TTS) methods have proven highly effective for LLMs. Existing TTS methods for vision-language models (VLMs), however, largely require open-weight model access or spend the additional compute on repeated sampling and post-hoc critique. We show that the errors of frontier VLMs are predictable from the input alone and largely shared across models, so test-time scaling can act on a likely error before the model answers. We therefore propose Test-Time Hinting, a method that improves VLM performance with a single call to the target VLM and requires only black-box API access, which makes it broadly applicable to frontier closed-weight models. A lightweight hint generator, trained on hints verified to repair real errors, writes a short "hint" that is prepended to the prompt and points the VLM to the relevant visual evidence without revealing the answer. Test-Time Hinting significantly improves the accuracy of multiple closed-weight VLMs on multiple-choice natural-image VQA benchmarks, and these gains generalize, without retraining, to unseen benchmarks and to unseen black-box and open-weight VLMs. Controls trace the gains to hints grounded in the visual evidence of each input and to training on verified repairs. Our results suggest that the predictability of VLM errors is a practical lever for test-time scaling, with one small model serving many frontier VLMs.
