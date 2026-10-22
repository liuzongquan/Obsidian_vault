---
title: "Randomized YaRN Improves Length Generalization for Long-Context Reasoning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.23687"
tags: ["Randomized YaRN", "长上下文", "位置编码"]
---

# Randomized YaRN Improves Length Generalization for Long-Context Reasoning

提出Randomized YaRN，在短上下文训练中随机采样YaRN位置编码并配合长度课程，提升16K至128K长上下文推理。

[阅读原文](https://arxiv.org/abs/2606.23687)

## 内容

arXiv:2606.23687v3 Announce Type: replace
Abstract: Large language models (LLMs) are typically pretrained on short sequences and then extended to work on longer sequences with additional training. However, such LLMs still struggle to further generalize to very long sequences. We propose Randomized YaRN, a training method that improves length generalization by combining YaRN-based positional extrapolation with randomized positional encoding and a length curriculum. During training on short context data, tokens are assigned YaRN positional encodings sampled from a larger position range, exposing the model to out-of-distribution positional representations even on short-context inputs. We evaluate Randomized YaRN on three challenging long-context reasoning benchmarks, BABILong, Multi-Round Coreference Resolution (MRCR), and LongBench v2. When training on data with short context, Randomized YaRN consistently improves reasoning performance on context lengths from 16K to 128K and outperforms standard fine-tuning, with the largest gains appearing at far out-of-distribution lengths. Our results suggest that progressively exposing models to OOD positional distributions provides an effective recipe for generalizable long-context reasoning.
