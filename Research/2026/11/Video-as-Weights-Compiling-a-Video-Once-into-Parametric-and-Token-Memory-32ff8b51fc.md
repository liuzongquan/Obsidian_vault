---
title: "Video-as-Weights: Compiling a Video Once into Parametric and Token Memory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28221"
tags: ["VaW", "视频编译", "LoRA权重"]
---

# Video-as-Weights: Compiling a Video Once into Parametric and Token Memory

提出Video-as-Weights将视频一次性编译为解释器VLM的LoRA权重与前缀令牌，大幅压缩上下文并提升小模型视频问答。

[阅读原文](https://arxiv.org/abs/2611.28221)

## 内容

arXiv:2611.28221v1 Announce Type: cross
Abstract: Vision-language models (VLMs) represent videos as thousands of visual tokens, creating a large key-value cache whose memory grows with video length. At the same time, small VLMs that fit on limited hardware understand video far worse than large models. Existing compression methods shorten visual tokens into a brief prompt to save memory, yet the small model still processes them through fixed weights and cannot close this capability gap.
To address both challenges, we introduce Video-as-Weights (VaW), which compiles a video once without seeing any question into the parametric and token memory of a frozen interpreter VLM. Specifically, a compiler VLM watches the video, and a single weight decoder jointly generates the interpreter's LoRA weights and optional prefix tokens from every compiler layer, enabling both same-model compilation and strong-to-weak transfer across model sizes and depths.
Across six video QA benchmarks, a 0.8B interpreter beats full in-context reading by 1.7 points when compiled by itself and by 4.3 points with a 9B compiler, reducing context from up to 8,192 visual tokens to 64 prefix tokens while using 5.5x less memory than the video's key-value cache. Generated weights add 3.9 points over token compression alone, and all-layer decoding outperforms layer-wise generation by 2.9 points. Mechanistic analysis shows that with prefix tokens, the weights mainly alter attention queries and MLP down projections to guide retrieval and store a baseline summary, whereas without tokens, they shift to attention output projections to write video content directly into the residual stream.
