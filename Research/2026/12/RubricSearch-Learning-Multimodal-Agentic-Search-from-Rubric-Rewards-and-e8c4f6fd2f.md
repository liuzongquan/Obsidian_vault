---
title: "RubricSearch: Learning Multimodal Agentic Search from Rubric Rewards and Experience-Conditioned Self-Distillation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39664"
tags: ["RubricSearch", "多模态搜索", "强化学习"]
---

# RubricSearch: Learning Multimodal Agentic Search from Rubric Rewards and Experience-Conditioned Self-Distillation

提出RubricSearch用评分细则奖励和经历条件自蒸馏训练多模态搜索智能体，9B策略平均准确率提升14.6点。

[阅读原文](https://arxiv.org/abs/2611.39664)

## 内容

arXiv:2611.39664v1 Announce Type: new
Abstract: Multimodal agentic search requires an agent to ground visual entities, gather web evidence, and compose a factual answer over many tool calls. Rewarding only final-answer correctness limits such agents in two ways: partial factual progress receives no credit, and group-relative objectives assign one trajectory-level advantage to decisions with very different roles. We present RubricSearch, a training recipe that addresses both limitations. An agent-based pipeline synthesizes visual questions that explicitly request intermediate facts and pairs each fact with a weighted, source-backed rubric criterion. Hierarchical trajectory distillation collects demonstrations by enlarging the search budget only after shorter attempts fail. During online RL, rubric rewards credit partial completion, while experience-conditioned self-distillation refines token-level advantages. A self-teacher sharing the policy's weights reads a same-task action--observation trace and rescores the student's sampled actions and answers; bounded log-probability gaps act as corrections without a learned critic. Experience serves only this auxiliary scoring and is absent from rollout generation and inference. Our analyses show that rubric-supervised progressive tasks raise the fraction of sampled groups with nonzero reward variance from 36.5% to 57.7% relative to endpoint-only training. Action--observation traces are better calibration context than reference answers, and moderate corrections applied only to actions and answers work best. Across six public benchmarks, the final 9B policy gains 14.6 percentage points in mean accuracy over tool-enabled Qwen3.5-9B.
