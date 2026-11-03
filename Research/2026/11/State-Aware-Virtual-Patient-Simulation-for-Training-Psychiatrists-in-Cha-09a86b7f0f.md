---
title: "State-Aware Virtual Patient Simulation for Training Psychiatrists in Challenging Clinical Scenarios"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02067"
tags: ["虚拟病人", "精神科培训", "状态建模"]
---

# State-Aware Virtual Patient Simulation for Training Psychiatrists in Challenging Clinical Scenarios

提出状态感知虚拟病人模拟流程，用学习型策略选择器控制挑战类型，再由LLM生成心理状态一致的回答。

[阅读原文](https://arxiv.org/abs/2611.02067)

## 内容

arXiv:2611.02067v1 Announce Type: new
Abstract: Psychiatrists must be prepared to manage patients exhibiting challenging psychological states, including suicidal ideation, hallucinations, and other high-risk behaviors. However, opportunities to safely practice such interactions are limited. While recent conversational agents can simulate patients, existing approaches largely rely on large language models (LLMs) to determine patient responses, making it difficult to consistently maintain psychological state, adapt to the clinician's responses, and generate clinically plausible challenges that meaningfully test the clinician. We present a state-aware virtual patient simulation pipeline for training psychiatrists in challenging clinical scenarios. The proposed system maintains an evolving patient state throughout the interaction and orchestrates patient behavior rather than leaving response generation entirely to an LLM. At each interaction, a learning-based behavioral strategy selector determines the type and level of challenge appropriate to the current patient and clinician context. The selected strategy, patient state, clinician response, interaction history, and relevant clinical knowledge are then provided as grounded context to an LLM to generate a semantically relevant and psychologically consistent patient response. Following each session, the system analyzes the interaction and provides feedback to the clinician on their communication and management of the virtual patient.
