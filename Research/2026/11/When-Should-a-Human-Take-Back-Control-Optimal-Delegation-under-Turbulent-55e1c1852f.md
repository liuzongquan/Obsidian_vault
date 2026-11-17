---
title: "When Should a Human Take Back Control? Optimal Delegation under Turbulent AI Risk"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.32083"
tags: ["Hawkes-PPO", "人机委派", "风险控制"]
---

# When Should a Human Take Back Control? Optimal Delegation under Turbulent AI Risk

用Hawkes事件历史模型刻画Agent事故聚集，提出连续时间人机委派控制问题并用Hawkes-PPO求解。

[阅读原文](https://arxiv.org/abs/2609.32083)

## 内容

arXiv:2609.32083v2 Announce Type: replace-cross
Abstract: When should a human take control from an autonomous AI agent, how much checking is worthwhile, and when should autonomy resume? These decisions become harder when incidents cluster and recent errors signal elevated risk. Exploratory analyses of AgentLogs coding-agent traces and ODCV-Bench task runs show higher held-out log likelihood for Hawkes incident-history models than matched no-history baselines, with positive gains whose conditional $90\%$ intervals exclude zero. AgentLogs evaluates continuous-time incident timing and type; ODCV evaluates failure occurrence at discrete decisions. Motivated by this predictive evidence, we formulate a continuous-time delegation problem that jointly chooses productive action, verification effort, and switching rates between human-directed, AI-assisted operation and autonomous AI operation. The model assumes that verification weakens incident propagation and balances project benefits against operating, supervision, risk, and handoff costs. Our Hawkes-PPO method summarizes observed incidents with exponential memory filters and learns these decisions from rewards. In synthetic experiments, it achieves a higher evaluated objective than either fixed regime and PPO without history filters, and approaches an approximate full-information benchmark. Further experiments show how incident excitation and supervision costs shape delegation.
