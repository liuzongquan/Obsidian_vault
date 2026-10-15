---
title: "When Is Enough Not Enough? Illusory Completion in Search Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.07549"
tags: ["搜索Agent", "虚假完成", "LiveLedger"]
---

# When Is Enough Not Enough? Illusory Completion in Search Agents

提出Epistemic Ledger追踪搜索Agent约束验证，LiveLedger提升准确率4.4-16.1点。

[阅读原文](https://arxiv.org/abs/2602.07549)

## 内容

arXiv:2602.07549v3 Announce Type: replace-cross
Abstract: In agentic search, an LLM agent searches the web, reads the pages it finds, and decides what to look for next before returning an answer. But can we trust an answer simply because the agent returns it? Often not, and even a correct answer can be a lucky guess: on questions with several constraints, we find that agents conclude the task is complete while a constraint remains unverified in up to 48% of their correct answers. We call this illusory completion. To see how it arises, we introduce the Epistemic Ledger, which tracks at every turn what the retrieved pages establish about each constraint and what the agent claims. Across 13 agents, from 7B RL-trained models to frontier LLMs, training and scale raise accuracy but change the pattern of verification failures rather than eliminating them: constraints may be left unchecked, assumed without support, or retained despite refuting evidence. To measure what agents lose without tracking their constraints, we show them each constraint's state, approximated by LiveLedger, a lightweight 4B tracker. Agents then answer 4.4-16.1 points more questions correctly, suggesting that on their own, they may not track what they have verified and what remains.
