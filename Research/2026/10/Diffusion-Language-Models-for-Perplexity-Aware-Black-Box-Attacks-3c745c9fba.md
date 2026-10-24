---
title: "Diffusion Language Models for Perplexity-Aware Black-Box Attacks"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-24T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31558"
tags: ["扩散语言模型", "黑盒攻击", "困惑度"]
---

# Diffusion Language Models for Perplexity-Aware Black-Box Attacks

将连续隐空间攻击耦合到扩散语言模型以生成自然对抗提示，字符级困惑度从千级降至3-5。

[阅读原文](https://arxiv.org/abs/2610.31558)

## 内容

arXiv:2610.31558v1 Announce Type: cross
Abstract: \emph{Continuous-space} attacks find prompts that trigger malicious behaviors, such as overthinking, in black-box LLMs by sampling or optimizing over a low-dimensional Gaussian latent space and decoding it to text through a \emph{random mapping} and nearest-token lookup. Because the random mapping is not learned from language, its prompts can be highly unnatural, and as such easily detectable through input guardrails, and the risk estimates they yield are not grounded in natural prompts. In this paper, we demonstrate that the same continuous latent-space framework can be coupled directly to a learned generative distribution over language, a continuous diffusion language model (dLLM), which removes the artificial random mapping while preserving the standard-Gaussian latent formulation and the downstream sampling or optimization procedure. We evaluate this approach under two settings: sampling-based estimation using \emph{RareTrap} and optimization-based search using \emph{ThinkTrap}. We find that character-level perplexity drops from $10^3$--$10^7$ to 3--5 in RareTrap and from 20--28 to 4.3--5.4 in ThinkTrap. We also find that model risk estimates can differ by an order of magnitude across the two mappings.
