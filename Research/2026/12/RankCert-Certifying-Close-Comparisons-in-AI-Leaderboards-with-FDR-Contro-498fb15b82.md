---
title: "RankCert: Certifying Close Comparisons in AI Leaderboards with FDR-Controlled Deployment Decisions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 67
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04061"
tags: ["RankCert", "排行榜认证", "FDR控制"]
---

# RankCert: Certifying Close Comparisons in AI Leaderboards with FDR-Controlled Deployment Decisions

RankCert把审计、污染与样本界限传播为置信区间与FDR控制决策，对过近比分选择弃权。

[阅读原文](https://arxiv.org/abs/2612.04061)

## 内容

arXiv:2612.04061v1 Announce Type: new
Abstract: Model leaderboards summarize many systems with a single automatic score, and when two systems score closely the com- parison is especially sensitive to a weak oracle, a finite sam- ple, and possible contamination. We introduce RankCert, a distribution-free framework that certifies the credibility of leaderboard comparisons by propagating stated audit, con- tamination, and finite-sample bounds into clean-performance intervals, certified partial orders, and FDR-controlled deploy- ment gates. RankCert certifies the decisions that survive these budgets and abstains on the rest, including no-go decisions as valid outputs. Across several code, instruction-following, and judge-based leaderboards, coarse tier structure is certified while comparisons between closely-scored systems require this certification; a set of deployment-relevant conclusions re- mains certifiable throughout. RankCert therefore reports cal- ibrated decisions: it says when a ranking, admission, or no-go is supported, and when scores are too close for the evidence to decide.
