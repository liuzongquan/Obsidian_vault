---
title: "Reinforcement Learning for Antibiotic Stewardship in a Simulated Hospital Ward with Coupled Within-Host and Transmission Dynamics"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38426"
tags: ["抗生素管理", "强化学习", "院内感染"]
---

# Reinforcement Learning for Antibiotic Stewardship in a Simulated Hospital Ward with Coupled Within-Host and Transmission Dynamics

PPO处方智能体在模拟病房中终末耐药比例48.24%，低于随机处方的62.63%，治愈率48.18%对32.85%。

[阅读原文](https://arxiv.org/abs/2611.38426)

## 内容

arXiv:2611.38426v1 Announce Type: cross
Abstract: Antimicrobial resistance is driven in part by how antibiotics are prescribed, which makes stewardship a central but difficult task. Each prescribing decision affects both the patient treated now and the resistance faced by the whole ward later. We study this trade-off with reinforcement learning. We build a virtual hospital ward that couples a dual-channel transmission model to a within-host competition between susceptible and resistant bacteria, where resistant bacteria carry a fitness cost. A prescriber agent, trained with Proximal Policy Optimization, chooses among antibiotics of different kill rate, cost, and residual activity against resistance, and optimizes a multi-objective reward that places treatment efficacy, resistance control, cost, and adverse effects on a common scale. The agent learns a severity-dependent, tiered strategy without a fixed severity-to-drug rule, although the reward's severity-dependent terms favor this pattern. In 50 evaluation episodes of a 200-slot, 30-day simulation, the PPO policy had a lower mean terminal ward-averaged resistant fraction than random prescribing (48.24% versus 62.63%) and a higher model-defined cure rate among ever-infected patients (48.18% versus 32.85%). The policy trained at the highest resistance penalty had a higher resistant fraction and a lower cure rate than the others. These results describe the specified simulation and have not been validated against hospital data.
