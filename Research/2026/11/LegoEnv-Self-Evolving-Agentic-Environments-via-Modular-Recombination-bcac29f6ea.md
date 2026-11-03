---
title: "LegoEnv: Self-Evolving Agentic Environments via Modular Recombination"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01834"
tags: ["LegoEnv", "智能体环境", "模块重组"]
---

# LegoEnv: Self-Evolving Agentic Environments via Modular Recombination

提出LegoEnv，用可复用环境原子构建并进化5465个验证环境，提升智能体训练与迁移效果。

[阅读原文](https://arxiv.org/abs/2611.01834)

## 内容

arXiv:2611.01834v1 Announce Type: cross
Abstract: LLM agents learn by interacting with environments, yet existing environments are designed for specific tasks and fail to generalize to new ones. Recent methods automate environment construction with LLMs. However, they generate each environment from scratch, neither reusing parts shared across environments nor carrying a fix from one environment to the rest. To address this, we propose a new paradigm of evolving environment atoms, which composes environments from reusable atoms (intent, rule, data and server) and evolves the atoms when an environment fails to give reliable feedback (e.g., an application lacks a tool the task requires). To instantiate this paradigm, we introduce LegoEnv, which builds 5,465 verified environments over 223 applications, and one round of evolution raises the share of solvable environments from 71.6% to 88.3%. On AutomationBench, SFT on these environments lifts Qwen3.6-27B from 16.0% to 32.0%, and RL with their verifiers lifts Qwen3.8-27B from 37.6% to 40.3%. Further analyses show steady gains with corpus size, transfer to unseen applications, and failures concentrated in a few shared root causes.
