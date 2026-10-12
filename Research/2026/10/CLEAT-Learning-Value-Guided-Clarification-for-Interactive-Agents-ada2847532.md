---
title: "CLEAT: Learning Value-Guided Clarification for Interactive Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12655"
tags: ["CLEAT", "澄清提问", "Qwen3-4B"]
---

# CLEAT: Learning Value-Guided Clarification for Interactive Agents

提出CLEAT框架，用配对rollout估计澄清价值并联合训练价值控制器与任务策略，在四个基准十个设置中取得最高均分，UserGym Travel提升13.2个点。

[阅读原文](https://arxiv.org/abs/2610.12655)

## 内容

arXiv:2610.12655v1 Announce Type: new
Abstract: LLM agents can execute increasingly complex tasks, but effective assistance also requires aligning their actions with goals and constraints that users may leave unstated. We study this problem as interactive intent alignment through clarification. Yet clarification is useful only when the agent can turn the answer into better decisions. As training changes how the agent handles incomplete information and uses additional answers, the same clarification can become more or less useful. We introduce CLEAT (CLarification through valuE-guided Agent co-Training), a framework that co-trains a clarification-value controller and the task policy from shared interaction outcomes. We formulate residual query value to measure the task utility gained by asking rather than proceeding under the current policy, and estimate it through paired rollouts from the same interaction history. These paired returns train the controller to predict clarification value and the task policy to select useful questions and act on the answers. The controller guides subsequent rollout collection, while outcomes from the updated agent provide new value labels that allow clarification guidance to adapt as the agent learns. With Qwen3-4B, CLEAT achieves the highest mean score in all ten evaluation settings across four benchmarks. Gains over the strongest baseline reach 13.2 and 6.5 percentage points on UserGym Travel and IN3 underspecification judgment accuracy, respectively. Ablations show that co-training improves the task policy even when the controller is removed at inference, while adapting clarification guidance to the evolving policy yields further gains.
