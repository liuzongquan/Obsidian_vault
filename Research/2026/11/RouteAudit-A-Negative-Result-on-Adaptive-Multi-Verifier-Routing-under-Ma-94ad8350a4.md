---
title: "RouteAudit: A Negative Result on Adaptive Multi-Verifier Routing under Matched Fixed-Subset Controls"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.02808"
tags: ["RouteAudit", "验证器路由", "负结果"]
---

# RouteAudit: A Negative Result on Adaptive Multi-Verifier Routing under Matched Fixed-Subset Controls

审计自适应多验证器路由，在与固定子集匹配对照下发现多数设定无可测增益，报告为负结果并给出统计口径教训。

[阅读原文](https://arxiv.org/abs/2610.02808)

## 内容

arXiv:2610.02808v3 Announce Type: replace
Abstract: Apparent savings from adaptive verifier routing can come from a fixed verifier subset. We audit GSM8K using cached Qwen3.5-0.8B or Qwen3.5-2B candidates paired with Qwen3-4B, three LLM verifiers, 1,319 held-out requests, and 5 router seeds. Our shared-fusion audit compares routers with the complete fixed-subset envelope, including zero-call abstention, under matched prices and scoring. Calibration-selected single-call verification matches full static verification in 3 of 4 cells. In a separate comparison using the original fusion rules and two-verifier catalog, archived learned and offline-RL routers lose 0.038 to 0.171 in quality against matched static SF+SA. Across 480 budget-matched offline fits in six router families, the family envelope gain is zero in each cell at the primary price. No locked router obtains a positive simultaneous bootstrap lower bound across 68 cell-by-price points. None is classified as complete-static dominant, and all 4 primary-price points are inconclusive. At the primary price, the tested-family gain upper bound is at most 0.002. The oracle headroom upper bound is 0.034 to 0.045, above our 0.01 margin, leaving meaningful gains open. At 45 of 64 grid points excluding the primary price, the oracle lower bound exceeds 0.01 and the tested-family upper bound is at most 0.01. Coverage of these envelope bounds remains unverified. At a true gain of 0.03, the procedure rejects on 44.1% of points, and planted-effect family coverage ranges from 0.923 to 0.931. We report lessons from this catalog.
