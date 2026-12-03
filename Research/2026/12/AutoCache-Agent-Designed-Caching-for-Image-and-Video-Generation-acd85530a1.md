---
title: "AutoCache: Agent-Designed Caching for Image and Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03856"
tags: ["AutoCache", "扩散缓存", "LLM搜索智能体"]
---

# AutoCache: Agent-Designed Caching for Image and Video Generation

AutoCache用大模型搜索智能体自动设计扩散缓存策略，三个骨干上取得1.99至3.14倍加速且保真度更优。

[阅读原文](https://arxiv.org/abs/2612.03856)

## 内容

arXiv:2612.03856v1 Announce Type: new
Abstract: Diffusion sampling is expensive because it repeatedly evaluates a large backbone. Caching accelerates it by reusing computations across steps. Existing methods use hand-designed signals and decision rules to determine when reuse is appropriate. These choices require expertise to develop. We introduce AutoCache, a training-free framework that uses a large language model (LLM) search agent to automatically discover caching policies for image and video generation. Each policy extracts signals from the sampling state and decides whether to compute the full backbone or reuse its cached residual. AutoCache searches these policies through repeated proposal and evaluation. The selected policies run directly during sampling without additional LLM calls. Across Qwen-Image-2.1, FLUX3-Image-Klein-Base, and Wan2.1-T2V-1.3B, one selected policy per backbone achieves 1.99--3.14$\times$ speedups over uncached inference while improving reference fidelity over the evaluated caching baselines. Our code will be released.
