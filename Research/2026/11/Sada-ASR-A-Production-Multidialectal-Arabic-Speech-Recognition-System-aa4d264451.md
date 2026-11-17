---
title: "Sada-ASR: A Production Multidialectal Arabic Speech Recognition System"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 85
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19512"
tags: ["Sada-ASR", "阿拉伯语ASR", "多方言"]
---

# Sada-ASR: A Production Multidialectal Arabic Speech Recognition System

多方言阿拉伯语ASR Sada-ASR在120小时测试集词错率11.69%，优于12个对比系统。

[阅读原文](https://arxiv.org/abs/2611.19512)

## 内容

arXiv:2611.19512v1 Announce Type: new
Abstract: Callers to Arabic customer-service lines speak their own dialect, while speech recognizers are built and evaluated mainly on Modern Standard Arabic (MSA). A recognizer that mishears the dialect breaks the call before anything else can help. We present Sada-ASR, the speech recognizer of EchoNova's production Arabic voice agent. On a 120-hour test set of MSA and eight dialects, it has the lowest word and character error rates of twelve systems, against eleven from Microsoft, ElevenLabs, Google, OpenAI, Speechmatics, IFM, Cohere, NVIDIA and Audar: 11.69% word error rate against 13.51% for the strongest, Microsoft's MAI-Transcribe-2 (a lead of 0.74 points on clips unaffected by that system's fixed number and script conventions), and 15.52% against 16.96% averaged over varieties. Its largest margins are on Omani (4.30 points), Egyptian (3.78) and Saudi (2.19) speech; it is level on Syrian and loses on Lebanese (24.96% against 23.05%), mostly because it writes Lebanese words in MSA forms and is less verbatim. On six public test sets its average word error rate under the leaderboard's current scoring is 17.17%, below every published figure we found, among them Falcon-ASR (20.92%), Jais-ASR (22.85%) and Audar-ASR-V1-Turbo (23.17%), though none of these states that it used that scoring, so the comparison is indicative. We describe the data pipeline and methodology behind Sada-ASR and release a 20-hour subset of the test set with our scoring code.
