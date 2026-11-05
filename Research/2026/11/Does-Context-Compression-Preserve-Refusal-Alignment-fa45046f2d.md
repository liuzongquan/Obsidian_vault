---
title: "Does Context Compression Preserve Refusal Alignment?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06380"
tags: ["上下文压缩", "拒答对齐", "Memory Steering"]
---

# Does Context Compression Preserve Refusal Alignment?

论文发现编码式上下文压缩虽重建保真仍削弱拒答，提出压缩空间的记忆引导推理时干预。

[阅读原文](https://arxiv.org/abs/2611.06380)

## 内容

arXiv:2611.06380v1 Announce Type: new
Abstract: Context compression reduces inference cost by encoding inputs into compact representations while preserving semantic content. An open question is whether semantic preservation alone is sufficient to maintain downstream behaviours such as refusal alignment. We investigate this question and find that encoder-based compression systematically weakens refusal behaviour in instruction-tuned language models, despite high reconstruction fidelity. This effect persists across model families and compression architectures. Mechanistic analysis shows that compression attenuates activation along the decoder's learned refusal direction. We further explore Memory Steering, a lightweight inference-time intervention that restores refusal rates to near-baseline levels without retraining and operates entirely in compressed representation space. These results demonstrate that semantic preservation does not guarantee behavioural preservation under compression, highlighting the need to explicitly preserve alignment-relevant features in compression-aware systems.
