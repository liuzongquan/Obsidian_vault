---
title: "Escaping Alignment: A Physical Trap Model of Best-of-N Jailbreaking"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.32116"
tags: ["BoN越狱", "缩放律", "温度依赖"]
---

# Escaping Alignment: A Physical Trap Model of Best-of-N Jailbreaking

提出势垒模型，用五个可解释参数刻画Best-of-N越狱在(N,M)与温度上的攻击面。

[阅读原文](https://arxiv.org/abs/2609.32116)

## 内容

arXiv:2609.32116v2 Announce Type: replace
Abstract: Best-of-$N$ jailbreaking (BoN) bypasses safeguards of aligned models by drawing $N$ independent augmentations of an unsafe prompt and sampling $M$ completions of each. Previous works have shown that the attack success rate (ASR) seems to follow a power-law in $N$, which we challenge. The exponent drifts with $N$, and the reported exponential crossover is consistent with a finite-size effect of the adversarial dataset. Little work has been done to explore the entire two-budget ($N, M$) attack surface as well as its dependence on the generation temperature $T$. We introduce a simple barrier model where each prompt has a baseline safety level and each augmentation a random thermally activated barrier. Then five numbers, each backed by an interpretable safety mechanism, determine the entire ($N, M$) attack surface. They extrapolate predictions from $N \leq 100$ to $N = 10^4$, collapse five distinct models on the same scaling function and predict ASR at different temperatures from the one they were fitted at. The extrapolation holds under two automated judges and on held-out prompts.
