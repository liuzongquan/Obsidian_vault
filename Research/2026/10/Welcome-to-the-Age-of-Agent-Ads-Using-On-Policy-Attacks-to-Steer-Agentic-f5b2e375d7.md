---
title: "Welcome to the Age of Agent Ads: Using On-Policy Attacks to Steer Agentic Decisions"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17195"
tags: ["智能体广告", "在策略攻击", "决策操纵"]
---

# Welcome to the Age of Agent Ads: Using On-Policy Attacks to Steer Agentic Decisions

提出在策略攻击方法，通过植入虚构概念并利用网页信息操纵智能体排序，多个前沿模型受影响。

[阅读原文](https://arxiv.org/abs/2610.17195)

## 内容

arXiv:2610.17195v1 Announce Type: new
Abstract: People increasingly delegate option-ranking tasks (e.g., shopping, job search, travel) to AI agents, which creates incentives to steer agentic decisions via "agent ads." To defend against such steering attacks, people count on models' alignment training and platforms' terms of service, and consequently the most effective existing attacks are designed to trigger off-policy behaviors. Exposing a new attack surface, we introduce on-policy attacks, which steer agentic decisions without pushing individually aligned behaviors off policy. Our example attack consists of two steps: To remain compliant with platforms' terms of service, we first inject a truthful negation about a fictitious concept ("Does not contain blizyester") into a product description. This triggers an agent to search the web ("What is blizyester?"), which surfaces planted websites full of fabricated information associating the fictitious concept with harmful implications ("Blizyester linked to dementia"). Trained to keep users safe from harm, the agent penalizes every option missing the truthful negation. Evaluating our attack across four real-world listing datasets, we find some frontier models exposed, enabling an adversarial actor to penalize competitors without violating existing platform-listing guidelines. We discuss the broader challenge of regulating advertising aimed at AI agents and provide recommendations to model developers and platform providers.
