---
title: "Emotion-Disentangled Memory Management Framework for LLM Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01725"
tags: ["情感记忆", "LLM Agent", "记忆管理"]
---

# Emotion-Disentangled Memory Management Framework for LLM Agents

提出情感解耦记忆管理框架EMMA，分离情感与事实记忆，在情感召回等指标提升超10%。

[阅读原文](https://arxiv.org/abs/2612.01725)

## 内容

arXiv:2612.01725v1 Announce Type: new
Abstract: Large Language Models (LLMs) and memory system agents have become essential for long-term conversational interactions. However, existing LLM-based conversational agents typically treat emotional information as general contextual tokens, resulting in uniform memory processing that dilutes personalization and undermines user trust. To bridge this gap, we propose an \textbf{E}motion-Disentangled \textbf{M}emory \textbf{M}anagement Framework for LLM \textbf{A}gents (\textbf{EMMA}). First, we introduce an \textbf{A}ffective \textbf{R}outing \textbf{G}ate Network (\textbf{ARG-Net}) that decouples memory encoding into two distinct routes: an affective route preserving sentiment polarity and intensity, and a contextual route capturing factual event progress. This disentanglement prevents emotional decay during memory consolidation. Second, we design a dynamic information maintenance and archival module that continuously updates high-frequency memories while offloading low-frequency information into long-term storage. To balance speed and accuracy, we propose a two-stage hybrid retrieval method that jointly accesses memories across both high-frequency memory pools and low-frequency vector databases. We evaluate our framework on EvoEmo and HLME datasets across five core metrics. Results show consistent superiority over state-of-the-art baselines in effectiveness and efficiency, with over 10\% gains in emotional recall, personalization alignment, and dialogue consistency.
