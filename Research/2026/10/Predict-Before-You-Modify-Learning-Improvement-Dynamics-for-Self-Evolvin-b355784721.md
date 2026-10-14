---
title: "Predict Before You Modify: Learning Improvement Dynamics for Self-Evolving Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13991"
tags: ["自进化智能体", "改进动力学", "预测"]
---

# Predict Before You Modify: Learning Improvement Dynamics for Self-Evolving Agents

提出可编辑的改进动力学模型IDM，在评估前预测修改效果并指导修订，在多语言编码等四个领域相对HyperAgents平均性能最高提升46%。

[阅读原文](https://arxiv.org/abs/2610.13991)

## 内容

arXiv:2610.13991v1 Announce Type: cross
Abstract: Self-evolving agents improve through repeated cycles of modification and evaluation. However, existing methods receive feedback on modifications only after costly evaluations, and aggregate scores may obscure distinctions between failures that require different repairs. We introduce predictive self-evolution through an editable Improvement Dynamics Model (IDM). Before evaluation, the IDM predicts task-level outcomes of a proposed modification and guides an optional revision. After evaluation, past modifications and their observed outcomes are used to improve the IDM, allowing predictive knowledge to accumulate across generations. The system can thus improve how it solves tasks, proposes modifications, and predicts their effects. Building on HyperAgents, we evaluate this approach across multilingual coding, paper review, robotics reward design, and Olympiad-level mathematical grading. Our approach outperforms HyperAgents across all four domains, with up to 46% higher average performance over generations. Gains also persist under matched token budgets that include both agent evolution and task evaluation, and extend to held-out tasks. Forecast accuracy improves as the IDM evolves, and the learned predictive knowledge transfers to improve evolution in a new domain.
