---
title: "Test-Time Hinting for Black-Box Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.16410"
tags: ["Test-Time Hinting", "黑盒VLM", "VQA"]
---

# Test-Time Hinting for Black-Box Vision-Language Models

提出Test-Time Hinting，训练轻量提示生成器为输入预测前置提示，仅需黑盒API单次调用即可提升闭源VLM在自然图像VQA上的准确率。

[阅读原文](https://arxiv.org/abs/2605.16410)

## 内容

arXiv:2605.16410v2 Announce Type: replace
Abstract: Test-time scaling (TTS) methods have proven highly effective for LLMs, yet their application to vision-language models (VLMs) remains relatively underexplored. Existing VLM TTS methods largely require open-weight model access or expensive repeated sampling, and are evaluated primarily on multimodal mathematical and scientific reasoning benchmarks rather than natural-image understanding. In this paper, we propose Test-Time Hinting, a method that improves VLM performance with a single call to the target VLM and requires only black-box API access, which makes it broadly applicable to frontier closed-weight models. Our method is motivated by the observation that VLM errors tend to cluster around recurring failure patterns that are shared across models and predictable from the input alone. We therefore train a lightweight hint generator model to predict, for a given test input, which "hint" should be prepended to the prompt, providing targeted contextual or procedural guidance that steers the VLM away from its characteristic failure modes without revealing the answer. We show that Test-Time Hinting significantly improves the accuracy of multiple closed-weight VLMs on natural-image VQA benchmarks and that these gains generalize to unseen benchmarks and VLMs without retraining the hint generator.
