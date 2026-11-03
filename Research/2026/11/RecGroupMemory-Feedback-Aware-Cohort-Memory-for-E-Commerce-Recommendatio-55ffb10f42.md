---
title: "RecGroupMemory: Feedback-Aware Cohort Memory for E-Commerce Recommendation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02453"
tags: ["RecGroupMemory", "队列记忆", "淘宝推荐"]
---

# RecGroupMemory: Feedback-Aware Cohort Memory for E-Commerce Recommendation

提出RecGroupMemory，为电商推荐编排LLM提供群体记忆并根据次日反馈修订，在淘宝低购买力用户中提升引导交易用户数1.78%。

[阅读原文](https://arxiv.org/abs/2611.02453)

## 内容

arXiv:2611.02453v1 Announce Type: new
Abstract: Cohort memory can support LLM-based recommendation planning through group-level user profiles and advice. As outcome feedback becomes available, this guidance may need to be updated while preserving the underlying observations. We present RecGroupMemory, a workflow that provides this memory to an orchestration LLM and separates memory construction from feedback-based revision. It uses feedback from the previous day to revise decision guidance, while validation checks keep selected source values unchanged. Online comparisons were conducted among Taobao users with low purchasing power selected by the business team. Relative to a no-memory baseline, memory without feedback and memory with feedback showed increases of 1.58% and 1.78%, respectively, in the number of guided transaction users.
