---
title: "TurnBench (v1) Can Be Solved Without Predicting Turn-Taking: Lessons for Turn-Taking Benchmarks"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05869"
tags: ["TurnBench", "轮次检测", "语音活动"]
---

# TurnBench (v1) Can Be Solved Without Predicting Turn-Taking: Lessons for Turn-Taking Benchmarks

指出TurnBench v1可用语音活动因果规则近满分通过，提出固定决策点打分协议并被采纳。

[阅读原文](https://arxiv.org/abs/2612.05869)

## 内容

arXiv:2612.05869v1 Announce Type: cross
Abstract: TurnBench is a recent benchmark for end-of-turn (EOT) and interruption (INT) detection. We show that under its original scoring (now v1), near-perfect scores are possible without predicting turn-taking: causal rules on voice activity reach recall of 0.984 (EOT) and 0.997 (INT) under the false-positive ceiling (0.965 and 0.978 with held-out selection and a margin), while a predictive model, the TurnBench voice activity projection (VAP) baseline, adds little. Because systems observe both speakers and windows stay open for up to 3 s, turn ends can be detected once the other speaker talks, and interruptions once the listener has talked long enough. The scoring also allows many predictions per event, caps false positives per span, and ignores latency. A stricter event-based variant removes these shortcuts but adds another: positives and negatives are filtered differently, so a voice-activity gate doubles VAP's score. We instead propose scoring probabilities at fixed decision points, filtering both classes identically, with threshold-free metrics. Current voice activity is then close to chance and VAP reaches an AUC of 0.80 (EOT) and 0.76 (INT), but recent talk time and speech probabilities remain informative. From these findings we derive suggestions for turn-taking benchmarks; the TurnBench authors have adopted the protocol.
