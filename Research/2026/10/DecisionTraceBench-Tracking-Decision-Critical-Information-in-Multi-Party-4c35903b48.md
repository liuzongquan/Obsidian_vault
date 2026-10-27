---
title: "DecisionTraceBench: Tracking Decision-Critical Information in Multi-Party Spoken Conversations"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34746"
tags: ["DecisionTraceBench", "语音状态追踪", "金融对话"]
---

# DecisionTraceBench: Tracking Decision-Critical Information in Multi-Party Spoken Conversations

发布中英金融多方对话的决策关键信息状态追踪基准，含100.39小时合成与8.61小时真人录音，现有系统轨迹级F1仅5.73%-21.35%。

[阅读原文](https://arxiv.org/abs/2610.34746)

## 内容

arXiv:2610.34746v1 Announce Type: new
Abstract: In high-stakes domains such as finance, critical information evolves through multi-party interaction. Recovering these changes and their sources is fundamental to reliable speech understanding. Existing speech benchmarks focus on transcription, local understanding, and turn-level state prediction, leaving joint decision evolution across speakers insufficiently evaluated. We introduce DecisionTraceBench, a speech state-tracking benchmark for Decision-Critical Information State Tracking (DCIST). It jointly evaluates decision event sequences, speaker attribution, scope, and temporal evidence, using trajectory-level F1 to measure complete event-chain recovery. Our dataset comprises Chinese financial dialogues involving two to four speakers, with 100.39 hours of synthetic audio and 8.61 hours of human-performed recordings. On a fixed cohort of human-performed recordings, five cascaded systems and two direct-audio models achieve DCIST scores of 5.73% to 21.35%. Ablations with speaker-labeled reference scripts and no temporal localization requirements yield a maximum score of only 38.72%. Audio perturbation experiments further show that overall transcription error rates do not adequately reflect complete trajectory recovery. These findings reveal limitations in jointly understanding information provenance and state evolution, providing a benchmark for evaluating decision-process understanding and decision traceability in high-stakes speech applications.
