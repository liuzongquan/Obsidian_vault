---
title: "Teacher-Aware Evolution of Heuristic Programs from Learned Optimization Policies"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.10634"
tags: ["启发式进化", "组合优化", "教师策略"]
---

# Teacher-Aware Evolution of Heuristic Programs from Learned Optimization Policies

提出教师感知进化框架，用已学习优化策略在候选启发式访问状态上给出动作偏好作为局部反馈，改进调度/路由/图优化基准表现。

[阅读原文](https://arxiv.org/abs/2605.10634)

## 内容

arXiv:2605.10634v2 Announce Type: replace
Abstract: LLM-based automatic heuristic design has shown promise for generating executable heuristics for combinatorial optimization, but existing methods mainly rely on delayed endpoint performance. We propose a \emph{teacher-aware evolutionary framework} that uses independently trained learned optimization policies as behavioral teachers. Instead of deploying or imitating the teacher, our method queries it on states visited by candidate heuristic programs and uses its action preferences as local feedback for evolution. The resulting search discovers static executable heuristics guided by both task performance and teacher-derived behavioral signals. Experiments on scheduling, routing, and graph optimization benchmarks show that our method improves over performance-driven LLM heuristic evolution baselines while requiring no neural inference at deployment. These results suggest that learned optimization policies can be repurposed as behavioral feedback sources for automatic heuristic discovery.
