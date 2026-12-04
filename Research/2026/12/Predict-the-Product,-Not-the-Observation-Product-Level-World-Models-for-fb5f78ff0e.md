---
title: "Predict the Product, Not the Observation: Product-Level World Models for Coding Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04946"
tags: ["PreVision", "世界模型", "编码Agent"]
---

# Predict the Product, Not the Observation: Product-Level World Models for Coding Agents

PreVision让编码智能体预测产品级结果，SWE-MM任务成功率提升10.4个百分点。

[阅读原文](https://arxiv.org/abs/2612.04946)

## 内容

arXiv:2612.04946v1 Announce Type: new
Abstract: World models predict how an environment changes in response to actions, helping LLM agents plan and learn. Existing agent world models mostly predict the next observation. For coding agents, however, observations often fail to reflect meaningful changes in program behavior: an edit returns the same confirmation whether or not it fixes a bug, and local tests can disagree with official outcomes. We argue that world models for coding agents should forecast the state of the product these agents build: whether the code passes official tests and how the rendered program behaves. We propose PreVision, a training approach that internalizes product-level world modeling to guide action selection. By writing verified product forecasts into the agent's reasoning at key decision points during training, PreVision teaches the agent to anticipate outcomes and act on its own predictions. On ProWM-Bench, which evaluates agent and world-model ability on the same real repository tasks, PreVision improves trial-level task success over agent-only training by 10.4 percentage points on SWE-MM and 7.7 points on SWE-rebench V2 + ScaleSWE, while also improving product-level prediction. These results show that learning to forecast product outcomes within the agent's reasoning translates world-model capability into better task completion.
