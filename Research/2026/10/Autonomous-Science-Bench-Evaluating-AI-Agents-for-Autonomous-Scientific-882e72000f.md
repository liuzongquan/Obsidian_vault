---
title: "Autonomous Science Bench: Evaluating AI Agents for Autonomous Scientific Discovery"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18449"
tags: ["科学发现", "智能体评测", "实验设计"]
---

# Autonomous Science Bench: Evaluating AI Agents for Autonomous Scientific Discovery

发布Autonomous Science Bench，含生物化学材料六项预算受限的设计-构建-测试-学习任务，最佳智能体配置144次试验成功率67%。

[阅读原文](https://arxiv.org/abs/2610.18449)

## 内容

arXiv:2610.18449v1 Announce Type: new
Abstract: AI agents for autonomous scientific discovery must decide which experiments to run under a limited budget. Most benchmarks for science agents provide fixed datasets, while others that support active experimentation largely rely on simulation. We introduce Autonomous Science Bench, an initial release comprising six budgeted design-build-test-learn campaigns grounded in published experiments across biology, chemistry, and materials science. Agents select batches of designs, receive measurements from a lab service, and use the results to guide subsequent experiments before delivering a predictive model. Success requires passing two calibrated gates: a discovery gate, which evaluates the designs the agent measured, and a learning gate, which evaluates its model's ranking of held-out designs. In a pilot evaluation of eight agent-model configurations and 144 trials, the best configuration succeeds in 67% of trials, while the hardest campaign is solved in only three of 24 attempts. The two gates reveal different weaknesses: some agents build accurate rankings but find too few promising designs, while others find promising designs but fail to predict which unseen designs will perform well. These differences are obscured by overall success rates alone. We release version 0.1 of the campaigns, lab runtime, and public leaderboard at https://yibow.me/autonomous-science-bench.
