---
title: "TurnMaster: A Synthetic Spoken Dialogue Benchmark for Voicebot End-Of-Turn detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05554"
tags: ["TurnMaster", "语音机器人", "轮次结束检测"]
---

# TurnMaster: A Synthetic Spoken Dialogue Benchmark for Voicebot End-Of-Turn detection

TurnMaster构建大规模合成语音对话语料，并提出响应时间条件化的流式端点检测模型。

[阅读原文](https://arxiv.org/abs/2612.05554)

## 内容

arXiv:2612.05554v1 Announce Type: new
Abstract: End-of-turn (EOT) detection enables real-time voicebots to respond promptly without interrupting within-turn pauses. However, existing resources may not jointly provide scale, task-oriented structure or temporal control required for EOT research. We introduce TurnMaster, a large-scale synthetic spoken-dialogue corpus derived from Taskmaster dialogues. It provides synthesized user speech, reference transcripts, dialogue-level speaker consistency, speaker-disjoint splits, and controllable variants incorporating disfluencies and extended pauses. The corpus is curated through dual-ASR validation and duration-based filtering. We also propose a response-time-conditioned streaming Conformer-Transducer, allowing EOT behavior to be adjusted at inference time. Experiments show that budget-conditioned training improves the latency/cutoff trade-off over fixed-budget models, both on TurnMaster and out-of-domain EOT-Bench evaluation.
