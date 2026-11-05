---
title: "Multi-User Large Language Model Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.08567"
tags: ["多用户Agent", "多主体决策", "隐私冲突"]
---

# Multi-User Large Language Model Agents

首次系统研究多用户LLM Agent，形式化多主体决策并揭示优先级、隐私与协调缺口。

[阅读原文](https://arxiv.org/abs/2604.08567)

## 内容

arXiv:2604.08567v3 Announce Type: replace
Abstract: Large language models (LLMs) and LLM-based agents are increasingly deployed as assistants in planning and decision making, yet most existing systems are implicitly optimized for a single-principal interaction paradigm, in which the model is designed to satisfy the objectives of one dominant user whose instructions are treated as the sole source of authority and utility. However, as they are integrated into team workflows and organizational tools, they are increasingly required to serve multiple users simultaneously, each with distinct roles, preferences, and authority levels, leading to multi-user, multi-principal settings with unavoidable conflicts, information asymmetry, and privacy constraints. In this work, we present the first systematic study of multi-user LLM agents. We begin by formalizing multi-user interaction with LLM agents as a multi-principal decision problem, where a single agent must account for multiple users with potentially conflicting interests and associated challenges. We then introduce a unified multi-user interaction protocol and design three targeted stress-testing scenarios to evaluate current LLMs' capabilities in instruction following, privacy preservation, and coordination. Our results reveal systematic gaps: frontier LLMs frequently fail to maintain stable prioritization under conflicting user objectives, exhibit increasing privacy violations over multi-turn interactions, and suffer from efficiency bottlenecks when coordination requires iterative information gathering.
