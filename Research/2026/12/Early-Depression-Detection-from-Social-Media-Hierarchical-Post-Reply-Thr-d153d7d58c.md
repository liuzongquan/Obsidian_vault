---
title: "Early Depression Detection from Social Media Hierarchical Post-Reply Threads via Longitudinal Conversational Graph Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 66
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03745"
tags: ["抑郁检测", "对话图", "社交媒体"]
---

# Early Depression Detection from Social Media Hierarchical Post-Reply Threads via Longitudinal Conversational Graph Learning

CARE用对话图与时间感知LSTM建模社交媒体帖子与回复，实现更早的抑郁风险检测。

[阅读原文](https://arxiv.org/abs/2612.03745)

## 内容

arXiv:2612.03745v1 Announce Type: new
Abstract: Individuals with depression may post social media content that reveals hints of their depressive states, offering opportunities for early detection and timely intervention. However, this faces several challenges. First, most social media posts are unlabeled or sparsely annotated, limiting supervised learning. Second, posts contain a complex temporal and conversational dynamics, making it difficult to capture transitions in depressive states. To address these issues, we propose CARE, a longitudinal Conversational Analysis with Relational and Evidence-guided graph learning for context-aware early depression risk detection. CARE models interactions between posts and responses as Conversational Graphs, employing localized attention to incorporate surrounding messages for context-aware understanding of a user's post. Context-enriched post embeddings are organized chronologically to form user-level temporal inter-graph connections, modeling the evolution of mental states across dialogues. These sequential representations are processed by a time-aware LSTM with adaptive forgetting, an enhanced variant of t-LSTM that dynamically adjusts memory states based on posting intervals. To handle sparse depressive annotations, CARE incorporates an evidence-guided semantic encoder enriching post representations with the Beck Depression Inventory-II (BDI-II) questionnaire and emotional features, then utilizes contextual graph pre-training to extract socially grounded depression signals. We evaluate CARE on Reddit posts from the CLEF eRisk 2025 and Moment of Change datasets. Results suggest that CARE achieves earlier and more reliable identification of at-risk users compared to state-of-the-art baselines. Beyond depression prediction, CARE unveils how unobserved mental states may underpin social media conversations, useful for studying social dynamics in mental health.
