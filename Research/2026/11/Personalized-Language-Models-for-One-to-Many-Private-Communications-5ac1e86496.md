---
title: "Personalized Language Models for One-to-Many Private Communications"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19155"
tags: ["TRACE", "个性化回复", "邮件"]
---

# Personalized Language Models for One-to-Many Private Communications

论文提出TRACE，用作者词汇习惯、联系人措辞和时间表达引导冻结LLM预测私人邮件回复。

[阅读原文](https://arxiv.org/abs/2611.19155)

## 内容

arXiv:2611.19155v1 Announce Type: new
Abstract: We study relationship-specific continual reply prediction for one-to-many private communication: a system predicts an author's reply to a recurring contact and updates its personalization state when the actual reply becomes available. We propose TRACE (Temporal Relationship-Aware Communication Evolution), which uses author-level lexical habits, contact-specific wording, and temporal expression estimates to guide a frozen language model, with a feedback-driven policy controlling revision. On 216 test emails from eight Enron users, all four main TRACE configurations achieve higher mean BLEU, ROUGE-L, and BERTScore and lower mean Reply Style MSE than Base LLM and Base RAG. Component ablations show mixed effects and do not establish statistically reliable improvements in Reply Style MSE after multiple-comparison correction. More accurate state forecasts and larger revision budgets do not consistently improve reply-level metrics. These exploratory findings expose the challenge of turning evolving relationship-specific expression estimates into useful generation guidance.
