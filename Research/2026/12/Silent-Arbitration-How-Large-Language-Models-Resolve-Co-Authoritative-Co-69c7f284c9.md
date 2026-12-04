---
title: "Silent Arbitration: How Large Language Models Resolve Co-Authoritative Conflicting Instructions"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27444"
tags: ["角色冲突", "静默仲裁", "指令遵循"]
---

# Silent Arbitration: How Large Language Models Resolve Co-Authoritative Conflicting Instructions

研究共同授权角色冲突，发现任务回答中约半数模型不披露冲突，静默自行仲裁。

[阅读原文](https://arxiv.org/abs/2611.27444)

## 内容

arXiv:2611.27444v3 Announce Type: replace
Abstract: Large language models increasingly receive high-level instructions about roles, values, interests, and communication style. Such instructions can conflict even when a prompt assigns them equal authority and provides no priority rule. We study co-authoritative persona conflict, in which a single prompt jointly assigns two opposing personas. Across eight conflict types grounded in published source material and five LLMs, we measure conflict acknowledgment, resolution strategy, and directional stance. When asked directly whether the two personas are compatible, models raise the conflict in 96% of responses, but in task responses half never mention it, revealing silent arbitration. Dominance accounts for 45% of responses under co-authoritative conditions, and 35% of compromise-labeled responses retain directional lean. Prompt framing further changes the visible form of arbitration substantially more than ordinary paraphrase variation. These findings show that evaluating instruction following should assess whether models disclose conflicts, how they resolve them, and which persona their responses favor.
