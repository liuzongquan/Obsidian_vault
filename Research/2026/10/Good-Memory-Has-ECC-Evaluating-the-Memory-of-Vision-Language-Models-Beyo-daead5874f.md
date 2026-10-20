---
title: "Good Memory Has ECC: Evaluating the Memory of Vision-Language Models Beyond Accuracy"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.00103"
tags: ["ECCBench", "VLM记忆", "校准"]
---

# Good Memory Has ECC: Evaluating the Memory of Vision-Language Models Beyond Accuracy

提出ECCBench，从效率、压缩与校准三维度评估视觉语言模型记忆，而非只看准确率。

[阅读原文](https://arxiv.org/abs/2609.00103)

## 内容

arXiv:2609.00103v2 Announce Type: replace-cross
Abstract: Memory is widely viewed as an important unsolved problem for LLMs and VLMs, and current benchmarks typically evaluate it by testing accuracy over long text or video. However, accuracy alone misses properties that matter for real long-horizon tasks. We introduce ECCBench, a benchmark and evaluation protocol that measures memory beyond a system's capacity--its raw accuracy at a specific budget--via three axes we call ECC: efficiency--the computation, in FLOPs, needed to answer from memory; compression--whether compressible inputs are remembered more accurately or efficiently; and calibration--whether the system abstains in response to its own uncertainty and the cost of an error. We find that pretrained VLMs compress their memory over text but not video and are poorly calibrated on both. Among a broader set of memory backbones, several non-Transformer architectures achieve better compression-calibration tradeoffs than RoPE Transformers, suggesting they may be useful components for agents operating over long horizons.
