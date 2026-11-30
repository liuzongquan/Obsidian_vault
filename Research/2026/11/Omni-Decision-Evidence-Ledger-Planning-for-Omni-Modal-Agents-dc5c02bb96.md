---
title: "Omni-Decision: Evidence-Ledger Planning for Omni-Modal Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.11433"
tags: ["Omni-Decision", "证据账本", "全模态智能体"]
---

# Omni-Decision: Evidence-Ledger Planning for Omni-Modal Agents

提出以证据账本替代对话历史的全模态智能体规划方案Omni-Decision，OmniGAIA准确率81.4%，单位问题成本约为Gemini-3.1-Pro的43%。

[阅读原文](https://arxiv.org/abs/2607.11433)

## 内容

arXiv:2607.11433v4 Announce Type: replace
Abstract: Omni-modal agents must seek evidence across video, audio, web pages, and computation to answer questions. Their main bottleneck is planning: noisy multimodal observations accumulate in conversation history and disrupt later decisions, while multimodal models have limited capacity for multi-step planning. Controlled backend replacements support this diagnosis: replacing the planner causes a much larger performance loss than replacing the perception backend. We present Omni-Decision, an omni-modal agent built on evidence-ledger planning: it replaces the growing dialogue history with an explicit evidence ledger that records what evidence is still missing, what has been confirmed, and where records conflict. A critic reads each noisy observation and passes only the usable content to the ledger, discarding the rest, so the planner works from a compact context throughout the task. Each run records the state, action, and verdict at every step, and supervised fine-tuning and decision-level reinforcement learning on these trajectories further improve the planner. Omni-Decision achieves state-of-the-art accuracy of 81.4% on OmniGAIA at approximately 43% of Gemini-3.1-Pro's cost per question, and 65.0% on WorldSense long-video understanding, level with the strongest end-to-end model.
