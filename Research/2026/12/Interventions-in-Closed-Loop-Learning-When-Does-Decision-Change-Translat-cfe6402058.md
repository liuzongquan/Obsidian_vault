---
title: "Interventions in Closed-Loop Learning: When Does Decision Change Translate into Performance Gain?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.14185"
tags: ["闭环学习", "干预机制", "决策改变"]
---

# Interventions in Closed-Loop Learning: When Does Decision Change Translate into Performance Gain?

提出信息重组-逃逸原则，区分系统状态变化与响应方式变化，在稀疏奖励RL等场景比较干预与延续的效果时序。

[阅读原文](https://arxiv.org/abs/2607.14185)

## 内容

arXiv:2607.14185v2 Announce Type: replace-cross
Abstract: Feedback guides decisions across reinforcement learning, Bayesian optimization, and collective routing, and raises related questions for ReAct agents and recursive self-improvement. When progress stalls, what additional feedback can change how a system makes decisions, and when does that change improve performance? We propose an information-reorganization-escape principle that distinguishes changes in a system's state from changes in how it responds to the same inputs. Under stable internal feedback, a drift bound shows how the initial-state term in the expected-deviation bound decays. An event-level relative-entropy bound gives the minimum divergence consistent with a specified increase in outcome probability. To test the principle, we compare intervention with matched continuation and identify the smallest tested budgets at which decision change and performance gain can each be detected. In sparse-reward reinforcement learning, a policy change was detectable at a smaller tested budget than the first certified performance gain. Misaligned feedback changed the policy without observed held-out success. In targeted Hartmann-6 optimization, the same ordering held under adjusted bootstrap intervals; conservative distribution-free bounds did not certify a decision threshold. In simulated ant routing, transferring the pheromone map at fixed recipient load improved subsequent delivery. These findings provide partial evidence for the principle and identify one mechanism through which an early intervention can influence later performance.
