---
title: "HERD: Harness-Evolving Recursive Distillation for Continual Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31401"
tags: ["HERD", "持续学习", "蒸馏"]
---

# HERD: Harness-Evolving Recursive Distillation for Continual Learning

提出harness进化加漂移约束蒸馏的混合持续学习框架HERD，在TRACE+17的25阶段任务流上取得最低遗忘率并保持通用能力。

[阅读原文](https://arxiv.org/abs/2610.31401)

## 内容

arXiv:2610.31401v1 Announce Type: cross
Abstract: Continual learning requires a model to keep acquiring new skills and knowledge without compromising its existing capabilities. Parametric methods suffer from catastrophic forgetting and loss of plasticity. Non-parametric methods, such as prompts, skills, and harnesses, leverage in-context learning but are limited by context length and lossy plain-text compression. To effectively combine their complementary strengths, we propose HERD (Harness-Evolving Recursive Distillation), a hybrid continual learning framework that learns efficiently in the harness and internalizes experience into cumulative capabilities via distillation. On the harness side, HERD continually refines its skills to capture reusable patterns, while retaining high-residual examples that the skills fail to capture in a bounded memory. On the parameter side, HERD performs drift-constrained distillation with dual anchors, substantially reducing forgetting over long recursive runs. On the 25-stage task stream of TRACE+17, under fixed memory and compute budgets, HERD matches the strongest parametric baseline in new-task acquisition while exhibiting the least forgetting and the strongest retention of general capabilities.
