---
title: "Real-Time Short-Response Selection for Spoken Dialogue Systems"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09057"
tags: ["短响应选择", "口语对话", "对比学习"]
---

# Real-Time Short-Response Selection for Spoken Dialogue Systems

提出实时短响应选择任务，用对比学习从预生成候选里挑选回应以掩盖生成延迟。

[阅读原文](https://arxiv.org/abs/2611.09057)

## 内容

arXiv:2611.09057v1 Announce Type: cross
Abstract: To realize spoken dialogue systems that can interact naturally with users, it is important for the system to respond to user utterances at appropriate timings. To achieve such natural turn-taking, the system needs not only to predict appropriate response timings but also to mask delays caused by language generation and speech synthesis so that they are not perceived by the user. We propose a real-time short-response selection task that can be integrated with existing turn-taking models to mask generation delay. To address this task, the proposed model learns the mapping between dialogue context and short responses using contrastive learning. When a turn-taking event is detected, the system selects a response from a set of pre-generated candidates. The selected response is played while the main response is being generated. Experimental results show that the proposed method learns to select short responses based on dialogue context, outperforming random and LLM-based baselines. Moreover, integrating response selection maintained turn-taking prediction performance and added minimal processing overhead.
