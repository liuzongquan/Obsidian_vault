---
title: "What Helps Denoising Can Hurt Memory: Rethinking History in Long Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00937"
tags: ["Commit Forcing", "长视频生成", "KV缓存"]
---

# What Helps Denoising Can Hurt Memory: Rethinking History in Long Video Generation

发现历史上下文在提交阶段会有害，提出免训练提交链规则，在6个生成器上提升60秒VBench质量与一致性。

[阅读原文](https://arxiv.org/abs/2611.00937)

## 内容

arXiv:2611.00937v2 Announce Type: replace
Abstract: Autoregressive video generators produce videos block by block from historical context. They are trained within a bounded horizon, whereas inference can extend far beyond it, causing temporal consistency to gradually decrease. Existing methods focus on eliminating this mismatch, but we instead ask whether the historical context used in training remains suitable for inference. Each block reads historical context in two stages, when denoising generates it and when committing writes it into the KV cache for later blocks. We find that older historical context such as the sink helps denoising but can hurt later blocks when read during committing, even in generators trained to read it there. We also show that as committing reads more preceding blocks, clip-to-clip Subject Consistency rises, plateaus, and then declines. We therefore propose Commit Forcing, a training-free rule that organizes committing into a chain. Each committing pass reads only the preceding block's stored KV, while denoising keeps the base historical context. Commit Forcing improves 60-second VBench Quality and Total on all 6 generators, by up to 1.27 and 1.10 points. Its consistency gains extend to 240-second videos, and it achieves an 82.9% win rate in overall human preference on 120-second LongLive videos.
