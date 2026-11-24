---
title: "ORDO: Fine-Grained Motion Understanding in Video LLMs via Order-Dependent Supervision"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28097"
tags: ["ORDO", "视频LLM", "顺序依赖监督"]
---

# ORDO: Fine-Grained Motion Understanding in Video LLMs via Order-Dependent Supervision

构造帧序不可丢弃的顺序必要监督，4000合成片段使多个视频LLM运动基准提升约5-7.6点。

[阅读原文](https://arxiv.org/abs/2611.28097)

## 内容

arXiv:2611.28097v1 Announce Type: new
Abstract: Video large language models (video LLMs) answer a wide range of questions about real videos, yet they remain weak at fine-grained motion such as whether an object speeds up or slows down. Existing methods train these models on synthetic motion clips, on order pretext tasks such as reordering shuffled clips, or with rewards that compare ordered and perturbed frames. None of them requires that the label be unrecoverable from the frames once their order is discarded, so a model can fit such data from static cues without learning to use frame order. We propose ORDO, a framework that builds this requirement into the training data. We define order-necessary supervision as data in which the unordered set of frames has the same distribution under competing labels, and we realise it for motion attributes with three constructions, time-reversal pairing, matched spatial extent and uniform interval coverage. A procedural curriculum of six motion primitives instantiates these constructions, and low-rank adapters of the language model are trained on it with an answer-level objective and self-distillation replay on real videos. With 4,000 synthetic clips, ORDO raises the mean accuracy over four motion benchmarks by +7.6, +4.9 and +5.1 points on Qwen3.5-9B, Qwen3-VL-8B and Molmo2-8B, while the same training with shuffled frames changes it by less than one point. Code and generator will be made publicly available.
