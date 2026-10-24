---
title: "HERD: Harness-Evolving Recursive Distillation for Continual Learning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-24T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31401"
tags: ["HERD", "持续学习", "递归蒸馏"]
---

# HERD: Harness-Evolving Recursive Distillation for Continual Learning

提出HERD混合持续学习框架，结合工具链演化与双锚漂移约束蒸馏，在TRACE+17任务流上遗忘最少。

[阅读原文](https://arxiv.org/abs/2610.31401)

## 内容

arXiv:2610.31401v1 Announce Type: new
Abstract: Continual learning requires a model to keep acquiring new skills and knowledge without compromising its existing capabilities. Parametric methods suffer from catastrophic forgetting and loss of plasticity. Non-parametric methods, such as prompts, skills, and harnesses, leverage in-context learning but are limited by context length and lossy plain-text compression. To effectively combine their complementary strengths, we propose HERD (Harness-Evolving Recursive Distillation), a hybrid continual learning framework that learns efficiently in the harness and internalizes experience into cumulative capabilities via distillation. On the harness side, HERD continually refines its skills to capture reusable patterns, while retaining high-residual examples that the skills fail to capture in a bounded memory. On the parameter side, HERD performs drift-constrained distillation with dual anchors, substantially reducing forgetting over long recursive runs. On the 25-stage task stream of TRACE+17, under fixed memory and compute budgets, HERD matches the strongest parametric baseline in new-task acquisition while exhibiting the least forgetting and the strongest retention of general capabilities.
