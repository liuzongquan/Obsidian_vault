---
title: "The World Won't Wait: Evaluating and Teaching Agents Under a Live Clock"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20665"
tags: ["RealtimeBench", "TORSI", "实时Agent"]
---

# The World Won't Wait: Evaluating and Teaching Agents Under a Live Clock

论文提出 RealtimeBench 在游戏持续运行时评测 Agent，并用双时间尺度离线递归自我改进将 Jev 得分从 13.51 提到 24.19。

[阅读原文](https://arxiv.org/abs/2610.20665)

## 内容

arXiv:2610.20665v1 Announce Type: new
Abstract: Large language model (LLM) agents can solve complex interactive tasks, yet reasoning and tool calls take time. In continuously changing environments, an otherwise correct action may arrive too late. We introduce RealtimeBench, with 180 tasks across six game types, to evaluate agents while games continue running during inference. Paired evaluations show that GPT-6.1-sol outperforms the faster Jev when games are paused, but falls behind when they keep running. We propose Two-Timescale Offline Recursive Self-Improvement (TORSI): a slow teacher studies failures and tests corrections in paused games between attempts, then writes reusable instructions for a fast student. The student acts without teacher calls during gameplay, and validation scores determine which updates are adopted. Two rounds raise Jev's average test score from 13.51 to 24.19 on a 0--100 progress scale, improving all six game types. The instructions also improve average scores for three other models without retuning. These findings point toward real-time intelligence: enabling powerful LLM agents to remain effective in a continuously changing world by organizing deliberation, learning, and action across timescales.
