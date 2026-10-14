---
title: "RECAP: Calibrating Low-Bit Reasoning Models on the History They Read"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15259"
tags: ["RECAP", "低比特量化", "推理模型"]
---

# RECAP: Calibrating Low-Bit Reasoning Models on the History They Read

提出RECAP量化校准方法，动态前缀校准保留历史依赖，W4A4KV4下MATH500提升13.3点、AIME-120提升15.8点。

[阅读原文](https://arxiv.org/abs/2610.15259)

## 内容

arXiv:2610.15259v1 Announce Type: new
Abstract: Low-bit quantization reduces the cost of serving reasoning models but can substantially degrade long chains of thought. Each step reads cached keys and values spanning thousands of tokens, allowing quantization errors to accumulate along the trajectory. Standard calibration operates on short segments that omit the earlier context needed by later reasoning steps. Even when this context is retained, cache reconstruction error alone does not capture how quantization errors affect subsequent attention. We present RECAP, a post-training quantization method that calibrates reasoning models on the history they read. Dynamic-prefix calibration separates long historical context from short-block reconstruction. It regenerates prefix keys and values with the current quantizer and rotates the active block to supervise every position along the trajectory. Prefix read geometry further supervises historical cache errors according to their effects on attention outputs, weighting key and value errors asymmetrically. With both components applied only during calibration, RECAP outperforms the baseline across multiple reasoning models and quantization settings. Under W4A4KV4, RECAP improves accuracy over the baseline by 13.3 percentage points on MATH500 with DeepSeek-R1-Distill-Qwen-1.5B and 15.8 points on AIME-120 with Qwen3-4B. These results highlight the importance of preserving historical dependencies during calibration for low-bit reasoning.
