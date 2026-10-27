---
title: "Rescuing Your Pruning: Rethinking Visual Token Pruning and Post-Training Recovery in MLLMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33688"
tags: ["视觉token剪枝", "后训练恢复", "MLLM加速"]
---

# Rescuing Your Pruning: Rethinking Visual Token Pruning and Post-Training Recovery in MLLMs

系统实验36种剪枝配置，发现后训练可挽回大部分损失，且编码器处保留40%token比投影器保留10%更快。

[阅读原文](https://arxiv.org/abs/2610.33688)

## 内容

arXiv:2610.33688v1 Announce Type: new
Abstract: Visual token pruning substantially reduces the inference cost of multimodal large language models (MLLMs), yet existing methods are mostly training-free and plug-and-play. They treat the resulting performance drop as an inevitable cost of compression and pursue increasingly complex pruning rules. We rethink this view through two questions: how much of the loss can post-training rescue, and, building on this recovery, how can joint compression push pruning to its limit? We curate a 282K-sample post-training mixture covering general VQA, reasoning, OCR, and grounding, and post-train 36 configurations that drop or merge tokens under a unified protocol. Post-training rescues most of the loss, even for OCR and grounding, and its adaptation gain in closing the gap between the pruned and the dense model grows as the budget tightens. For joint compression, we find that the vision encoder, not the LLM, dominates prefill time in native-resolution MLLMs, so where tokens are removed matters more than how many: keeping 40% of tokens at the encoder runs faster than keeping 10% at the projector. Our best configuration prunes the encoder lightly and the projector aggressively, leaves the LLM intact, and keeps general understanding and reasoning at the dense level. It accelerates the LLM stage by 3.49x but the end-to-end time-to-first-token by only 1.54x, showing that LLM-stage speedups overstate end-to-end gains. We hope these findings offer insights for future research on joint visual token compression. Our data, protocol, and code will be released.
