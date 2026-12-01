---
title: "UpLoop: Upcycling Large Language Models with Gated Loop"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.25004"
tags: ["UpLoop", "层级循环", "2倍加速"]
---

# UpLoop: Upcycling Large Language Models with Gated Loop

提出逐层循环的后训练方案UpLoop并加隐维门控，Qwen3-4B在R=3时20个基准平均提升6.17%，推理提速2倍以上。

[阅读原文](https://arxiv.org/abs/2610.25004)

## 内容

arXiv:2610.25004v2 Announce Type: replace-cross
Abstract: Looped large language models trade parameter storage for recurrent computation, but most are trained from scratch. In practice, pretraining with looped depth is expensive, making post-training upcycling of a pretrained non-looped LLM an attractive alternative. We introduce \textbf{UpLoop}, a post-training recipe based on \emph{layer-wise} recurrence. Instead of looping a whole model or a middle block, UpLoop loops each selected layer locally, preserving the pretrained depth hierarchy and avoiding feature-space mismatch. To make loop execution useful, we add hidden-wise gates on the attention and MLP residual branches, so later loops act as progressive refinements rather than redundant rewrites. Empirically, UpLoop breaks the commonly observed saturation at two loops ($R=2$) in prior looped models. Starting from Qwen3-4B Base and applying SFT, UpLoop improves the average accuracy across 20 benchmarks by 6.17\% at $R=3$. We use $R=3$ as the main setting for the best accuracy--cost trade-off, while both native and extrapolated $R=4$ yield further gains. UpLoop also generalizes to the MoE backbone Ling-3.0 Tiny, improving the 17-benchmark average by 4.54\%. At inference time, UpLoop further supports practical acceleration via self-speculative decoding and KV-Cache or recurrent-state sharing, achieving over $2\times$ speedup.
