---
title: "MELT: Multimodal Efficient Layer Trimming without Labels"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00402"
tags: ["MELT", "层裁剪", "多模态蒸馏"]
---

# MELT: Multimodal Efficient Layer Trimming without Labels

MELT在无标签条件下按层跳过后的隐状态漂移评分裁剪多模态模型解码器，去掉25%层仍保留84-90%性能。

[阅读原文](https://arxiv.org/abs/2612.00402)

## 内容

arXiv:2612.00402v1 Announce Type: new
Abstract: Multimodal models keep improving, largely by growing in size. This growth puts them out of reach wherever a model has to run on local hardware, as it often must in medicine for reasons of privacy. We present MELT, a method that trims the decoder of a large multimodal model without ground-truth responses. MELT scores a layer by skipping it and measuring how far the hidden states of all later layers drift from those of the original model. Layers are removed by a greedy algorithm, with the scores computed again after every removal. The trimmed model is then repaired in two stages by low-rank adapters placed only around the removed layers, first on hidden states and then on the output distribution of the original model. The same recipe, with the same hyperparameters, applies to vision-language, audio-language and audio-vision-language models. Across 27 benchmarks, the trimmed models retain 84% to 90% of the original performance with 25% of the layers removed, and MELT obtains the highest overall performance among the compared layer-selection methods on all three model families. The recovery trains 0.5% of the weights and takes less than one hour on a single GPU for Qwen3-VL-8B.
