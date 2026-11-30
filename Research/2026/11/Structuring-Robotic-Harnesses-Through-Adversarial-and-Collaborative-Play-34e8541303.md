---
title: "Structuring Robotic Harnesses Through Adversarial and Collaborative Play"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37676"
tags: ["RALLY", "代码策略", "LIBERO"]
---

# Structuring Robotic Harnesses Through Adversarial and Collaborative Play

RALLY将对策性环境变异与协作式相关任务结合为双人博弈精化机器人代码策略，真机新任务成功率92.5%。

[阅读原文](https://arxiv.org/abs/2611.37676)

## 内容

arXiv:2611.37676v1 Announce Type: cross
Abstract: Robotic harnesses let foundation models solve physical tasks through generated code policies. However, these policies still struggle to remain robust to variations in objects and their locations, camera views, or backgrounds, and to generalize across tasks. In this paper, we argue that refining a code policy only on the given task and scenes leaves failures in new scenes or tasks undetected until deployment. Inspired by how coaches rally with players to expose weaknesses and teach new skills, we introduce RALLY, a harness-agnostic framework that structures policy refinement as a two-player game. Alice is an additional agent that reads the policy of an existing harness (Bob) and proposes environment variations or related tasks on which Bob refines it. We consider two settings. To improve policy robustness, Alice acts as an adversary and proposes task-preserving variations (e.g., camera views or object positions) meant to break the current policy. To help the policy generalize across tasks, Alice acts as a collaborator and proposes related tasks (e.g., manipulating a different object), and Bob extends the same policy to solve each new task. We refine all policies on LIBERO. With Alice as an adversary, RALLY raises zero-shot success for ASPIRE (+19.9%), RHO (+15.0%), and GaP (+13.7%) on LIBERO-Pro, LIBERO-Plus, and LIBERO-MAX. With Alice as a collaborator, policies refined on one task of a suite reach 62.8% average success on the suite's other tasks, compared with 11.7% without Alice. Notably, RALLY enables Sonnet 5.5 to outperform Fable 5.2 at a third of its cost, and our simulation-refined policies succeed in 92.5% of real-robot trials on new tasks.
