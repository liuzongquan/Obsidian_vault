---
title: "A multi-domain physical AI agent for operating energy systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39146"
tags: ["物理AI Agent", "能源系统", "核反应堆控制"]
---

# A multi-domain physical AI agent for operating energy systems

用单一语言模型智能体跨核反应堆、汽轮机与水力发电机生成物理指令并给出解释。

[阅读原文](https://arxiv.org/abs/2611.39146)

## 内容

arXiv:2611.39146v1 Announce Type: new
Abstract: Energy infrastructure is operated to achieve human objectives, but each objective must be expressed through physical commands specific to each system, and the operating knowledge that determines those commands is built separately for each system. Here we investigate a language-model-based multi-domain physical AI agent that learns from simulated and measured operating records to generate numerical commands together with physical explanations from human-readable states and objectives. One model without domain-specific modules operates across transient nuclear-reactor kinetics, Rankine-cycle turbine operation and a physical hydraulic-electric generator. It matches separately trained models, with mean absolute errors of 0.75 MW and 0.49 MW on reactor and turbine simulations and 0.62 mW on the first hardware request after each setpoint change. The same model controls the physical generator for 455 consecutive requests over 53.6 min with a tracking mean absolute error of 0.41 mW and no parameter updates, and sustained hardware operation is also achieved with a second language-model backbone. Each proposed command arrives with a learned physical rationale that an operator can review. Comparisons with the pretrained backbones show that joint training preserves the separation between domains while changing the representations within each domain. These results establish that operating capabilities governed by different physics can be acquired, explained and examined within one language model.
