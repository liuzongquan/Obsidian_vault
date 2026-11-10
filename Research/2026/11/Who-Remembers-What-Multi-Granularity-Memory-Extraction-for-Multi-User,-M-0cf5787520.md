---
title: "Who Remembers What? Multi-Granularity Memory Extraction for Multi-User, Multi-Agent Interaction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10439"
tags: ["MixUA", "多粒度记忆", "CrossLearnBench"]
---

# Who Remembers What? Multi-Granularity Memory Extraction for Multi-User, Multi-Agent Interaction

提出按用户-智能体配对、用户、智能体、全局四级作用域分配记忆的MixUA，通过率提升最多16点且隐私泄漏率极低。

[阅读原文](https://arxiv.org/abs/2611.10439)

## 内容

arXiv:2611.10439v1 Announce Type: cross
Abstract: Self-evolving agents improve their own skills, memory, and harness code from experience without retraining the base LLM, and group-evolving agents go further by sharing these lessons across agents. Yet most such systems overlook that sharing across users and heterogeneous agents requires deciding who can benefit from each lesson and what information must remain private. We present MixUA, a memory system that distills independent user-agent trajectories into lessons and assigns each lesson to a user-agent pair, user, agent, or global scope according to whom it benefits and what it may disclose. For evaluation, we introduce CrossLearnBench, a mixed-user-agent benchmark that pairs established agent tasks with user preferences and privacy probes that test whether private facts leak into memory other users can read. With five users and seven agents, MixUA raises pass rates by up to 16 points over no memory and 5 over a single global memory, even on tasks previously tried only by other users on other agents. It retains up to 90% of previously stated preferences, and at most 0.02% of privacy probes find a planted private fact in a forbidden scope. We hope MixUA offers a scalable path toward a global system where users and agents co-evolve.
