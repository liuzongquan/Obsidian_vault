---
title: "Semantic-Guided Geometric Decoding for Token-Efficient Visual Grounding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22577"
tags: ["SemGeo", "视觉定位", "单格token"]
---

# Semantic-Guided Geometric Decoding for Token-Efficient Visual Grounding

提出用单个网格token粗定位、几何解码器并行回归框坐标，八个基准中六个F1最优且生成吞吐提升2.07倍。

[阅读原文](https://arxiv.org/abs/2611.22577)

## 内容

arXiv:2611.22577v1 Announce Type: new
Abstract: Multimodal large language models (MLLMs) provide a unified interface for language-conditioned visual perception. In pixel-to-sequence grounding, autoregressive coordinate generation requires multiple sequential decoding steps per box, increasing inference cost with the number of instances. Pixel-to-embedding methods reduce this overhead but lack explicit spatial encoding when using a shared special token. We introduce SemGeo, a token-efficient visual grounding framework that represents each instance with a single grid token for coarse localization. A geometric decoder reuses visual features and hidden states to recover precise discrete box coordinates in parallel. To train proposal generation and box localization together, we introduce Gaussian soft labels that encode coordinate distances during supervised fine-tuning (SFT). Reinforcement post-training further combines box-set rewards with coordinate supervision on model-generated proposals. This stage trains the language model and geometric decoder on their own predictions to mitigate the mismatch between teacher-forced training and inference. Across eight benchmarks spanning object detection, referring object detection, and document layout grounding, SemGeo achieves the highest F1@mIou among compared MLLMs on six benchmarks. It also delivers $2.07\times$ and $1.25\times$ the mean box-generation throughput of representative grounding baselines under vLLM and Transformers, respectively, while achieving higher accuracy in both comparisons.
