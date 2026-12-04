---
title: "SENTINEL: Weakness-Targeted Task Evolution for Training Multi-Turn Tool-Using LLM Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.12908"
tags: ["SENTINEL", "多轮工具Agent", "任务进化"]
---

# SENTINEL: Weakness-Targeted Task Evolution for Training Multi-Turn Tool-Using LLM Agents

提出按策略弱点持续演化训练任务的SENTINEL，Qwen3.5-27B的τ-Knowledge通过率由25%升至60.8%。

[阅读原文](https://arxiv.org/abs/2606.12908)

## 内容

arXiv:2606.12908v2 Announce Type: replace
Abstract: Language model agents are increasingly effective at solving realistic tasks through multi-turn tool use, but training reliable tool-using agents remains challenging. While reinforcement learning provides an on-policy paradigm for improving agents from their own environment interactions, its effectiveness depends heavily on the training tasks. When training tasks are fixed before training, the task distribution can become increasingly mismatched with the policy's evolving capabilities, causing many rollouts to be spent on uninformative tasks. We propose SENTINEL, which tracks the outcome of every training task and keeps generating new tasks that target the current policy's weaknesses, so that the task distribution evolves with the policy. It makes mastered tasks harder, diagnoses never-solved tasks and builds easier variants around where the agent fails, and turns the failures on partly solved tasks into new tasks. On $\tau$-Knowledge and $\tau^2$-Bench, SENTINEL improves the pass rate over GRPO across three domains. With SFT followed by SENTINEL, the pass rate of Qwen3.5-27B on $\tau$-Knowledge improves from 25.0% to 60.8%.
