---
title: "TrackMem: Tracking Evolving Beliefs in Long-Horizon Financial Dialogue"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02001"
tags: ["TrackMem", "金融对话", "记忆追踪"]
---

# TrackMem: Tracking Evolving Beliefs in Long-Horizon Financial Dialogue

提出TrackMem逐说话者图记忆，追踪金融对话中修正数字与立场，并发布FinLoCoMo基准。

[阅读原文](https://arxiv.org/abs/2611.02001)

## 内容

arXiv:2611.02001v1 Announce Type: cross
Abstract: Memory systems for LLM agents are evaluated mostly on social dialogue, where facts accumulate and rarely change, so remembering reduces largely to finding the turn in which something was said. Financial dialogue breaks this assumption: figures are revised, stances shift without being restated, rules stated once govern later questions, and a single company is discussed under several analytical lenses. Memory systems that retrieve the passages most similar to a question, or the most recent ones, therefore return superseded values, miss rules that share no wording with the question, and cannot recover a stance spread across sessions. We present TrackMem, a per-speaker graph memory that tracks the history of figures, separates perspectives by entity and lens, and preserves each speaker's actions in chronological order. To evaluate it, we introduce FinLoCoMo, a benchmark of 15 long-horizon investment conversations with 765 questions in two splits: one following the LoCoMo categories and one targeting four failure modes. With two readers, TrackMem outperforms existing memory systems on both splits. On the failure-mode split it reaches 73.9% macro accuracy against 69.4% for the strongest baseline, with the largest gains on questions about revised figures (86.5% against 73.4%).
