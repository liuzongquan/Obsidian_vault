---
title: "SaliMory: Orchestrating Cognitive Memory for Conversational Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.04120"
tags: ["SaliMory", "对话记忆", "个性化"]
---

# SaliMory: Orchestrating Cognitive Memory for Conversational Agents

提出认知结构化记忆框架SaliMory，四数据集上QA准确率72.9%、良好个性化率39.8%。

[阅读原文](https://arxiv.org/abs/2606.04120)

## 内容

arXiv:2606.04120v3 Announce Type: replace-cross
Abstract: Recall and personalization, enabled by memory, are pivotal to a lifelong conversational agent. However, simply expanding context windows with raw retrieval degrades reasoning quality, while training memory agents via standard reinforcement learning creates a severe credit assignment bottleneck in a multi stage pipeline. To solve this, we introduce SaliMory, a framework that learns to manage and utilize a cognitively structured memory spanning user facts, preferences, and working memory. By introducing novel stage wise process rewards and reward decomposed contrastive refinement, SaliMory provides isolated supervision for distinct memory operations (selective filtering, consolidation, and cue driven recall) end to end. Across four datasets, SALIMORY records the highest Good Personalization rate at 39.8% and the best QA accuracy at 72.9%, while consistently producing the least vague and most factual memories, keeping vagueness under 20% and factuality above 89%.
