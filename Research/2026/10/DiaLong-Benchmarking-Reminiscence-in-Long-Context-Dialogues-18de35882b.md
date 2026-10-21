---
title: "DiaLong: Benchmarking Reminiscence in Long-Context Dialogues"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25463"
tags: ["DiaLong", "长对话记忆", "事实召回"]
---

# DiaLong: Benchmarking Reminiscence in Long-Context Dialogues

发布DiaLong长上下文对话基准，含100段人机扩展对话，用40条候选事实测试模型记忆召回。

[阅读原文](https://arxiv.org/abs/2610.25463)

## 内容

arXiv:2610.25463v1 Announce Type: new
Abstract: How well can transformer-based Large Language Models (LLMs) retain and recall memories in long contexts of dialogue? LLMs are known to forget long-range factual information in their context, yet the field lacks a comprehensive benchmark to quantitatively assess these shortcomings. We present DiaLong, a long-context dialogue dataset and accompanying memory task that standardizes evaluation in this space. It consists of 100 unique conversations created by humans and then augmented with LLMs, extending beyond lengths found in existing datasets. Our selected memory task is fact recall: classify 40 candidate facts about a dialogue as true or false. This task directly probes the model's ability to actively retain and retrieve information, serving as a critical measure of memory within extended conversational contexts. In testing both the latest LLMs and proposed memory enhancements on DiaLong, we demonstrate that more work needs to be done to enable LLMs with better memory performance. By enhancing memory capabilities, LLMs can improve in maintaining coherence, relevance, and human-like interaction over extended conversation. Improving these capabilities will help LLMs fulfill diverse user needs and expectations in various conversational scenarios.
