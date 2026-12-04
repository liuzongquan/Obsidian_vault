---
title: "Loop Deeper or Branch Wider? Final-Loop Mixtures for Looped Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04683"
tags: ["循环语言模型", "末循环混合", "分支加宽"]
---

# Loop Deeper or Branch Wider? Final-Loop Mixtures for Looped Language Models

末循环双分支并行混合在150M-500M模型多数设定胜过多跑一层，单token生成时间少14-29%。

[阅读原文](https://arxiv.org/abs/2612.04683)

## 内容

arXiv:2612.04683v1 Announce Type: new
Abstract: Looped language models reuse one block of layers several times per token, thus the usual way to give them more compute is running another loop. Unfortunately, each extra loop helps less as models get deeper. Going from two to three loops lowers perplexity by 4.9% in our 150M-parameter model but by only 1.1% at 500M. We ask whether this compute is better spent branching wider than looping deeper. Our final-loop mixture runs the last loop twice in parallel, from the usual hidden state and from a learned offset of it, and mixes the two next-token predictions with a learned gate. A mixture with $L$ loops costs as much to train per token as a plain model with $L+1$ loops, so we compare the two directly, trained on the same 10B tokens of FineWeb-Edu. Across models with 150M to 500M parameters, the mixture is better in 5 of 6 in-distribution and all 6 out-of-distribution settings, and its lead grows with depth. In a control at 150M and 250M, it also beats a plain $(L+1)$-loop model grown from the same checkpoint with the same weight on its final prediction. Because its two branches run side by side, the mixture needs 14-29% less time per generated token than the deeper model at batch size one, with the same key-value cache. The mixture's gains come mostly from rare, hard-to-predict words, which lifts accuracy on language-modeling and cloze benchmarks.
