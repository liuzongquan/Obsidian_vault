---
title: "Behavioral Traits as Privileged Supervision for Self-Distilled Reasoning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35669"
tags: ["τ-OPSD", "行为特质", "自蒸馏"]
---

# Behavioral Traits as Privileged Supervision for Self-Distilled Reasoning

提出特质引导的在线策略自蒸馏τ-OPSD，将真实性等行为特质转为特权监督，在Qwen3 1.7B-8B上平均数学准确率领先。

[阅读原文](https://arxiv.org/abs/2611.35669)

## 内容

arXiv:2611.35669v1 Announce Type: cross
Abstract: Behavioral traits are commonly studied as alignment targets for large language models. These general dispositions also shape how models approach reasoning and problem solving, motivating their use as reusable teaching principles. We propose trait-guided on-policy self-distillation ($\tau$-OPSD), which converts behavioral traits into privileged supervision for reasoning. A trait-conditioned self-teacher provides dense token-level guidance on student-generated trajectories, enabling the student to learn from these qualities without retaining trait instructions at inference. We instantiate the framework with truthfulness, encouraging justified inference, uncertainty checking, and self-correction. To adapt this guidance, $\tau$-OPSD uses hard-sample learning to provide local-progress instructions for budget-exhausted trajectories and an outcome-aware stance gate to reinforce, suppress, or exclude supervision according to its consistency with task outcomes. Reference answers are used only for verification and never enter the teacher context. Across Qwen3 models from 1.7B to 8B, $\tau$-OPSD leads the compared methods in average math accuracy and improves abstention under insufficient evidence. Gains with additional behavioral traits, including planning and exploration, demonstrate that the framework generalizes beyond truthfulness.
