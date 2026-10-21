---
title: "Learning Transferable Latent User Preferences for Human-Aligned Decision Making"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.12682"
tags: ["CLIPR", "用户偏好", "自然语言规则"]
---

# Learning Transferable Latent User Preferences for Human-Aligned Decision Making

CLIPR将用户偏好表示为自然语言规则，在偏好模糊数据集上匹配基线且LLM调用减少96%。

[阅读原文](https://arxiv.org/abs/2605.12682)

## 内容

arXiv:2605.12682v2 Announce Type: replace
Abstract: Large language models (LLMs) are increasingly used as reasoning modules in many applications, yet they often struggle to produce human-aligned decisions. Human-aligned decision-making requires accounting for both explicitly stated goals and latent user preferences that shape how ambiguous situations should be resolved. Existing approaches either learn these preferences through continual per-interaction feedback, which is costly for both the user and the agent, or keep them implicit in dialogue transcripts or example sets tied to a single model. We present CLIPR (Conversational Learning for Inferring Preferences and Reasoning), a framework that represents user's preferences as an explicit, compact set of natural-language rules used at inference time for human-aligned decision-making. CLIPR elicits these rules from conversational input, monitors decision accuracy, and consults the user when performance degrades unexpectedly. CLIPR revises the learned rules, based on the conversation, only if it does not reduce accuracy on scenarios already processed. Evaluations on three preference-ambiguous datasets show that CLIPR matches or outperforms baselines while using up to 96\% fewer LLM calls than continual-feedback preference learning. Our results also show that rules learned by one LLM transfer unchanged to others, and that our approach can recover from corrupted rules. In a user study with 30 participants, CLIPR outperformed baselines and was rated as requiring less effort than continual-feedback learning.
