---
title: "What Does My Plan Change? Learning Plan-Conditioned Agent Responses from Matched Interventions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05887"
tags: ["AARI", "计划条件预测", "驾驶仿真"]
---

# What Does My Plan Change? Learning Plan-Conditioned Agent Responses from Matched Interventions

提出AARI模块让冻结MTR关注自车计划，在匹配干预数据上训练，响应误差降42-56%。

[阅读原文](https://arxiv.org/abs/2612.05887)

## 内容

arXiv:2612.05887v1 Announce Type: new
Abstract: Interactive planners query motion predictors with candidate ego plans, yet these predictors are trained on driving logs in which each state is observed under a single ego plan. We show in simulation that, at a fixed training budget, such supervision leaves a plan-conditioned forecaster nearly blind to the plan. On held-out CARLA scenes, a pretrained forecaster with a plan pathway recovers at most 14% of the agents' response to an alternative plan, even when it is trained on the futures realized under both plans with the same budget as our model. We obtain the missing supervision through matched interventions, which execute two plans from the same simulator state. Each plan is executed twice so that spontaneous switches in the simulated traffic are not mistaken for responses. On these pairs, we train Action-Agent Relational Injection (AARI), a small module through which a frozen Motion Transformer (MTR) attends to the ego plan. We supervise the difference between the two forecasts both in the predicted distribution and in each candidate trajectory. Compared with a control trained on the same executions and budget but without the paired losses, AARI reduces the response error by 42-56% in unseen towns and recovers 43-58% of the response. Single-plan rollouts with random plans and 2.5 times as many executions recover 35%, and a rule based on the Intelligent Driver Model (IDM) recovers 33%. The benefit carries over to unseen plans and to matched interventions on nuPlan logs with IDM agents.
