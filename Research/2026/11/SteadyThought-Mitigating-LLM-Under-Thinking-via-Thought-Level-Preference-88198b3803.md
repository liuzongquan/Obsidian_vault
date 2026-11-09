---
title: "SteadyThought: Mitigating LLM Under-Thinking via Thought-Level Preference Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.25045"
tags: ["SteadyThought", "under-thinking", "偏好优化"]
---

# SteadyThought: Mitigating LLM Under-Thinking via Thought-Level Preference Optimization

把思考不足建模为切换点偏好问题做思考级偏好优化，最多减少63.8% token且保持推理准确率。

[阅读原文](https://arxiv.org/abs/2610.25045)

## 内容

arXiv:2610.25045v2 Announce Type: replace
Abstract: Flexible switching between reasoning trajectories (i.e., thought switching) has significantly enhanced the reasoning capabilities of Large Reasoning Models (LRMs). However, existing models often switch excessively yet fail to sustain promising reasoning thoughts, a phenomenon termed "under-thinking". While recent efforts suppress switching to mitigate this, such over-correction may discard valuable trajectories. To address this challenge, we propose Steady Thought (ST), a novel thought-level preference optimization framework. ST formalizes under-thinking as a preference issue at switching points, forcing single-path continuations from identified points to yield high-quality reasoning. Then, ST performs thought-level preference optimization by treating the newly generated response as preferred and the original one as dis-preferred. Experiments across multiple models and datasets show that ST effectively reduces token consumption, achieving reductions of up to 63.8%, while maintaining strong reasoning accuracy. Further analysis suggests that ST helps models acquire a generalizable ability to reduce redundant switching across domains and languages. Code is available at https://github.com/MIRALab-USTC/SteadyThought.
