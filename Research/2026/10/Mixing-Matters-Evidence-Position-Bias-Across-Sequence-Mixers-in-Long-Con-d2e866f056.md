---
title: "Mixing Matters: Evidence Position Bias Across Sequence Mixers in Long-Context Question Answering"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31135"
tags: ["位置偏差", "长上下文", "Mamba"]
---

# Mixing Matters: Evidence Position Bias Across Sequence Mixers in Long-Context Question Answering

通过移动单一金标文档对比Transformer、状态空间与混合Mamba，发现Transformer存在开头优势，两类模型均偏好结尾证据。

[阅读原文](https://arxiv.org/abs/2610.31135)

## 内容

arXiv:2610.31135v1 Announce Type: cross
Abstract: Long-context models often use answer-bearing evidence less effectively when it appears away from a prompt boundary. We compare this position bias across Transformer, state-space, and hybrid Mamba architectures by moving one gold document through a fixed set of nine distractors. The evaluated Transformers show a beginning advantage that the evaluated state-space models lack, while both families favor evidence near the end. A matched pure-versus-hybrid Mamba comparison points in the same direction but remains statistically uncertain. The family difference appears among models that can answer the task. Transformer primacy reappears on synthetic retrieval, where state-space ceiling prevents a family comparison. A corpus swap within one state-space architecture changes overall accuracy without a detectable change in curve shape. Prompt changes can create or nearly remove a beginning advantage. Position remains decodable across architectures even when response curves differ, and attention concentration near initial tokens covaries with beginning sensitivity in the tested Transformer family. These exploratory results show that effective context use depends on the evaluated architecture family, capability, task, and prompt, without isolating the sequence mixer as the sole cause.
