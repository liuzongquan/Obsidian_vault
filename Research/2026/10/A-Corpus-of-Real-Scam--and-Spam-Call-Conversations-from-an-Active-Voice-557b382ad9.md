---
title: "A Corpus of Real Scam- and Spam-Call Conversations from an Active Voice-Agent Honeypot"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 70
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.29528"
tags: ["诈骗语料", "语音蜜罐", "10,015通电话"]
---

# A Corpus of Real Scam- and Spam-Call Conversations from an Active Voice-Agent Honeypot

公开主动式语音Agent蜜罐采集的诈骗通话数据集，含10015通来电、约895小时音频与32万余轮转写，并提供标注与基线检测评测。

[阅读原文](https://arxiv.org/abs/2609.29528)

## 内容

arXiv:2609.29528v2 Announce Type: replace-cross
Abstract: Real conversations between fraudsters and their targets are among the most informative artifacts for studying telephone scams, yet also the scarcest: passive honeypots overwhelmingly capture automated messages and hang-ups, large-scale studies characterize call metadata rather than dialogue, and manual scam-baiting does not scale. We present a dataset of real scam-call conversations collected by an active voice-agent honeypot. Dedicated numbers are seeded into the lead-generation channels fraud operations harvest; inbound callers are answered by a low-latency conversational agent that adopts a plausible target persona and sustains the interaction while every call is recorded, transcribed, and automatically labeled. Over an initial 53-day window we captured 10,015 inbound scam and spam calls (6,601 with two or more turns): roughly 895 hours of audio and 328,869 transcribed turns from 5,665 distinct originating numbers. Under a holistic classifier the substantive calls are predominantly predatory-but-legal lead generation ("spam", about three in five), while about one in seven is an outright "scam" (949 in this snapshot). Each call carries a turn-level transcript, three-channel audio, per-turn latency telemetry, and layers of automatic labels, including a holistic scam/spam/legitimate judgment corroborated by independent human review (75% agreement on the binary decision). We describe the collection system, the record structure, and technical validation of the corpus's realism and label quality, including that the agent is recognized as non-human in only about 5% of engaged calls. We also benchmark established scam-detection methods, where detectors trained on published synthetic dialogue collapse in precision on real traffic.
