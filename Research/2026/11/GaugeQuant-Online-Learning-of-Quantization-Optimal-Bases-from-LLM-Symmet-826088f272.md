---
title: "GaugeQuant: Online Learning of Quantization-Optimal Bases from LLM Symmetries"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.20757"
tags: ["GaugeQuant", "量化基", "Qwen-2.5"]
---

# GaugeQuant: Online Learning of Quantization-Optimal Bases from LLM Symmetries

提出GaugeQuant在线学习量化最优基，在Qwen-2.5 0.5B上显著降低W4A16困惑度。

[阅读原文](https://arxiv.org/abs/2607.20757)

## 内容

arXiv:2607.20757v3 Announce Type: replace-cross
Abstract: Transformers are known to have internal continuous symmetries that leave outputs invariant while altering how activations are distributed across coordinates, and hence how well they quantize. GaugeQuant leverages this in-training by introducing a LogSumExp term to the loss that breaks the symmetries, thus selecting a basis that minimizes activation outliers. A stop-gradient operator ensures that only rotation matrices are updated, yielding the language modeling objective completely unaltered. Our quantization strategy requires no specific calibration data, no quantization simulation, and adds a small inference overhead. As a proof of concept, we evaluate on WikiText-2 perplexity and zero-shot reasoning. On Qwen-2.5 0.5B, GaugeQuant reduces perplexity (e.g. $25.62 \to 16.76$ under W4A16) and improves zero-shot accuracy. On LLaMA-2 7B, perplexity improves but downstream accuracy does not. The code is available at: https://github.com/MPedraBento/gauge-quant.
