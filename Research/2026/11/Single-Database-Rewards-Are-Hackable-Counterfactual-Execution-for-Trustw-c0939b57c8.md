---
title: "Single-Database Rewards Are Hackable: Counterfactual Execution for Trustworthy Text-to-SQL RL"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34363"
tags: ["text-to-SQL", "反事实奖励", "奖励作弊"]
---

# Single-Database Rewards Are Hackable: Counterfactual Execution for Trustworthy Text-to-SQL RL

研究文本到SQL强化学习中的奖励可作弊问题，提出反事实数据库奖励，将获全额奖励的错查询从29.5%降至16.8%。

[阅读原文](https://arxiv.org/abs/2611.34363)

## 内容

arXiv:2611.34363v1 Announce Type: cross
Abstract: Reinforcement learning (RL) for text-to-SQL agents pays a query when its result matches the reference on one database. However, a wrong query can match by luck when the data lack the rows that expose its bug. We study a counterfactual-database (CF) reward that also runs the final query on a few hidden, code-generated copies of the database and pays only if all results match (strict form) or by the share matched (mean form). On 1,302 synthetic audit questions, the strict form lowers the share of buggy queries paid in full from 29.5% to 16.8% and of reward hacks from 54.1% to 1.9%, rejecting 0 of 2,847 correct queries; copies from a family-blind generator do about as well. In a controlled GRPO comparison on a 3.35B model with three seeds per arm, training on the mean form did not improve in-domain accuracy (8.4% vs 11.7%), because the two rewards disagreed on only 5-7% of rollouts; on Spider it gained 1.6 points. One seed reverses both signs, so single-seed reward comparisons mislead. Code: https://github.com/RishiiGamer2201/counterfactual-sql-rewards ; data, models, demo: https://huggingface.co/counterfactual-sql
