---
title: "Look Again, Then Trust: Question-Conditioned Zooming for Low-Resolution VLM Inference"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05322"
tags: ["二次放大", "低分辨率VLM", "训练免调"]
---

# Look Again, Then Trust: Question-Conditioned Zooming for Low-Resolution VLM Inference

提出问题条件化视觉放大：用低分辨率推理的图文注意力选区并将全分辨率token追加进同一KV缓存，约0.45倍全图耗时，并发现二次查看稳定性比置信度更能预测结果一致性。

[阅读原文](https://arxiv.org/abs/2612.05322)

## 内容

arXiv:2612.05322v1 Announce Type: cross
Abstract: Vision-language models (VLMs) spend most of their inference cost on visual tokens, so a natural strategy is to answer from a low-resolution view and look again only when needed. We study a training-free second look, question-conditioned visual zooming: the question-to-image attention already computed in the low-resolution pass selects a region, and the full-resolution tokens of that region are appended to the same KV cache, at about 0.45x the full-image time. At matched measured time it is on par with a ViCrop-style crop that re-encodes the region, while prefilling about half as many visual tokens; the crop is more accurate only when given more time. Our main finding concerns what the second look reveals: second-look stability, whether the answer survives the zoom, predicts agreement with full-image inference better than confidence (pre-registered on six models of four families, with exceptions), and better than random zoom, re-prompting, sampling consistency, P(True) and semantic entropy where tested; erasing the region's pixels removes the advantage. As an action, the zoom pays on images far above the full-image cap: on V\* and HR-Bench 4K/8K it beats uniformly raising the resolution at matched time on Qwen2.5-VL-3B and -7B, and with a gate beats a confidence cascade on one of the two models; the gate itself adds little. We report where looking again does not pay and list every registered test, failures included.
