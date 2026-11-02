---
title: "Hawkeye: Reading Illegible Text with Vision Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41254"
tags: ["Hawkeye", "BSTRB", "模糊文本识别"]
---

# Hawkeye: Reading Illegible Text with Vision Language Models

构建8,398样本模糊场景文本基准BSTRB，微调的Hawkeye在20像素及以下文本上超过更大VLM且支持单次实时推理。

[阅读原文](https://arxiv.org/abs/2610.41254)

## 内容

arXiv:2610.41254v1 Announce Type: new
Abstract: While modern Vision-Language Models (VLMs) have been remarkably successful in general scene text recognition, they consistently struggle with the long-tail distribution of text that is degraded by motion blur or low resolution. These limitations are particularly apparent in egocentric applications like smart glasses, where text is often captured in noisy environments. In this paper, we introduce the \textbf{BSTRB} (Blurry Scene Text Recognition Benchmark), a novel benchmark of 8,398 noisy image samples with high-fidelity annotations derived from 1,699 real-world video sequences. To support this, we present \textbf{Hawkeye}, a VLM fine-tuned on BSTRB to read and reason about illegible text by leveraging contextual priors and pixel-level alignment. Our results show that \name matches much larger VLMs on BSTRB overall and exceeds them on text at or below 20 pixels, in a single pass suited to real-time deployment. We characterize the resolution at which current VLMs begin to fail.
