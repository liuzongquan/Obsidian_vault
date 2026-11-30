---
title: "Static Content First, Dynamics on Top: Refining the Mean for Text-Video Retrieval"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35148"
tags: ["文本视频检索", "均值分解", "CLIP"]
---

# Static Content First, Dynamics on Top: Refining the Mean for Text-Video Retrieval

将帧嵌入分解为均值与偏差，仅用偏差过时序变换器，六个基准最优且检索约快1000倍。

[阅读原文](https://arxiv.org/abs/2611.35148)

## 内容

arXiv:2611.35148v1 Announce Type: new
Abstract: The fastest text-video retrieval models built on CLIP turn a video clip into a single vector, which is computed offline and compared with the query vector by one dot product. The frames of a clip are highly similar, so their mean holds most of the content; changes over time are small deviations from it. Prior methods such as CLIP4Clip feed frame embeddings directly to a temporal transformer and may miss how the clip evolves, because they are dominated by their shared content. Instead, we separate the frame embeddings into their mean and the deviations, and feed only the deviations to a temporal transformer. Starting from this mean, the clip vector attends to the transformer outputs to add what it still lacks, and a null slot lets it add little or nothing when the clip is mostly static. This runs once per clip, independently of the query, so each clip stays one vector that holds both static and dynamic content. On Something-Something v2, whose queries describe actions, our method outperforms every baseline. Taking the better of its results with and without distillation, it is the best on six of ten benchmarks and within 0.8 R@1 of the best on the others. It retrieves about 1,000x faster than the heaviest models.
