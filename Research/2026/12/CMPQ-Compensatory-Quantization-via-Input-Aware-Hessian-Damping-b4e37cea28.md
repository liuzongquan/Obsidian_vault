---
title: "CMPQ: Compensatory Quantization via Input-Aware Hessian Damping"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39190"
tags: ["CMPQ", "量化", "Hessian阻尼"]
---

# CMPQ: Compensatory Quantization via Input-Aware Hessian Damping

提出CMPQ，利用量化与全精度输入的差异重塑GPTQ曲率，把补偿集中到干净输入子空间，2比特下优于基线。

[阅读原文](https://arxiv.org/abs/2611.39190)

## 内容

arXiv:2611.39190v1 Announce Type: cross
Abstract: As large language models (LLMs) scale, post-training weight quantization (PTQ) has become a standard tool for deploying them on commodity hardware with little loss in quality. However, existing quantization solvers such as GPTQ calibrate each weight matrix against a corrupted signal: the calibration input observed at any deep layer is the output of the cumulative quantized chain, not a clean full-precision reference. We propose CMPQ (Compensatory Quantization), which reframes the corruption as evidence about which input directions have become unreliable and tells the solver to stop spending its compensation budget on them. CMPQ measures the divergence between the quantized and full-precision input and uses it to reshape the curvature that GPTQ already relies on, redirecting compensation onto weights attached to clean input subspaces and cutting the propagation path of upstream noise. On the Qwen3 family at three sizes (4B / 8B / 14B), CMPQ improves over GPTQ and is competitive with GPTAQ at 3-bit; at 2-bit, where GPTQ and AWQ collapse to near-random accuracy, it outperforms all baselines.
