---
title: "Revisiting Compact Streaming Video Memory: Preserving Both Past and Present"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38573"
tags: ["StreamLoG", "流式视频", "记忆压缩"]
---

# Revisiting Compact Streaming Video Memory: Preserving Both Past and Present

提出免训练流式记忆StreamLoG，解耦保留内容与读取时机，状态对比评测同时答对率22.0%对最强方法15.2%。

[阅读原文](https://arxiv.org/abs/2611.38573)

## 内容

arXiv:2611.38573v1 Announce Type: new
Abstract: In streaming video understanding, questions may ask about either the current scene or an earlier moment; e.g., after a drive from day to night, the answer to "Is it daytime?" is 'no' for the current scene but 'yes' for the beginning of the drive. Yet existing benchmarks evaluate state tracking and history recall separately. To address this, we introduce State-Contrastive Evaluation (SCE), a complementary protocol that jointly scores prior- and current-state questions, testing whether a memory keeps both. With SCE, we find that bounded-memory methods, which discard or merge the past, often lose prior states, whereas retrieval-based methods, which read the past for every question, let it interfere with current-state answers. We therefore propose StreamLoG, a training-free memory that decouples what to keep from when to read. It stores each past frame as compact low-rank residuals over shared statistics, keeping every frame retrievable. It looks back only when the recent frames barely change the model's representation of the question, limiting interference with current-state answers. On SCE, StreamLoG answers both prior- and current-state questions at the same moment correctly in 22.0% of pairs, versus 15.2% for the strongest method, while a recent-frame baseline strong on existing benchmarks does so in only 4.8%, below a text-only model. On three existing benchmarks, ours remains competitive while using about 1/16 of the uncompressed KV memory per frame in FP16.
