---
title: "Separating Automation Gains from Agent Contributions in AI-Assisted Model Validation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27094"
tags: ["智能体归因协议", "银行模型验证", "对照实验"]
---

# Separating Automation Gains from Agent Contributions in AI-Assisted Model Validation

提出分离自动化收益与智能体贡献的分阶段架构与归因协议，但尚无真实LLM智能体被评估。

[阅读原文](https://arxiv.org/abs/2611.27094)

## 内容

arXiv:2611.27094v1 Announce Type: cross
Abstract: LLM agents are being proposed for bank model validation, yet evaluations that compare agent-assisted work with manual practice credit the agent with gains that come from digitized evidence and deterministic tests. We propose a staged architecture in which an LLM-free controlled workflow (P1) is both the fallback and the control arm for individually authorized agent tasks (P2), and an attribution protocol that credits an agent only for faults P1 does not already report. The protocol charges decoy false alarms, unnecessary actions and endorsed developer assertions, counts invalid outputs as misses, folds newly automatable findings back into P1 with discovery credit, and fixes safety bounds and a break-even cost gate in advance. On a synthetic credit-scorecard harness, five scripted reference policies show why this matters: naive case accuracy (4/6) and pooled detection (3/5) tie four flawed policies, whereas the protocol separates all five and credits only the reference policy with detection beyond P1. One fold-back round raises a P1-parroting policy's naive scores without any change to the policy. A regression matrix of sixteen mutants covers nine ways in which earlier versions of the evaluation passed misleadingly. No LLM agent has been evaluated yet; we specify a falsifiable pilot.
