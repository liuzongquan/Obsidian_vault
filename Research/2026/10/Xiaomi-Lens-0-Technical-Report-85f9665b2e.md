---
title: "Xiaomi-Lens-0 Technical Report"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23279"
tags: ["Xiaomi-Lens-0", "视觉隐变量", "RefCOCO"]
---

# Xiaomi-Lens-0 Technical Report

小米发布 4B 多模态模型 Xiaomi-Lens-0，用视觉隐变量解码掩码，RefCOCO 系列平均提升 5.6 分。

[阅读原文](https://arxiv.org/abs/2610.23279)

## 内容

arXiv:2610.23279v2 Announce Type: replace
Abstract: Multimodal large language models (MLLMs) answer questions about whole images well, yet they still struggle with fine-grained region understanding. A key reason is that text-only supervision never specifies which regions support an answer. To close this gap, we present Xiaomi-Lens-0, a 4B MLLM built on Qwen3.5 that predicts masks from its own visual representations. Specifically, a lightweight decoder combines vision-encoder patch features with the language model's mask-token states, termed visual latents, so that mask supervision reaches the shared backbone without an additional segmentation encoder. Because each latent decodes to a mask, the model can interleave reasoning with region-specific latents and thus think with visual latents, while grounded reasoning traces supervise the intermediate regions referenced during chain-of-thought. As a result, across all eight RefCOCO, RefCOCO+, and RefCOCOg splits, Xiaomi-Lens-0 gains 5.6 points on average over Qwen3.5 in referring comprehension and achieves the highest segmentation cIoU among compared models. Moreover, it surpasses Qwen3.5 across all perception benchmarks.
Homepage: https://seerray-lab.github.io/Xiaomi-Lens-0
