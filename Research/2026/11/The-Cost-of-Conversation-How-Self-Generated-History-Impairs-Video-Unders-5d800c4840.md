---
title: "The Cost of Conversation: How Self-Generated History Impairs Video Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36473"
tags: ["多轮视频理解", "对话历史", "Reply Masking"]
---

# The Cost of Conversation: How Self-Generated History Impairs Video Understanding

研究多轮对话历史对视频理解的影响，发现保留模型自答显著降低准确率，并提出Reply Masking干预。

[阅读原文](https://arxiv.org/abs/2611.36473)

## 内容

arXiv:2611.36473v1 Announce Type: new
Abstract: Video-language models often answer a question accurately when all clues arrive at once, yet fail when those same clues arrive across dialogue turns even though the video frames remain visible throughout the conversation. Across 10,023 annotation-verified queries over 6,822 videos, five synthetic and real-world tasks, and 18 open-weight and proprietary models, single-turn clue lists (CONCAT) retain 97.0% of single-turn prose (FULL) accuracy, whereas multi-turn delivery (SHARDED) retains 75.2%, a 21.8-percentage-point conversational drop beyond list formatting. Controlled history interventions show that retaining the model's own earlier replies accounts for a substantial share of this loss, alongside turn-level factors such as user-turn fragmentation, while wrong early commitments actively bias subsequent answers. Moreover, under equal-budget greying of annotated supporting versus non-evidence frames, retained replies dampen behavioural sensitivity to supporting visual evidence, whereas removing those replies restores visual sensitivity across all seven tested models. Motivated by this diagnosis, omitting or position-masking prior assistant replies (Reply Masking) provides a simple, zero-extra-pass primary intervention at inference time, while instance-specific Clean-State Steering (CleanTurn) serves as a model-dependent extension when residual turn-fragmentation loss remains.
