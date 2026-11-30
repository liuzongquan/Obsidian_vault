---
title: "Drift or Immaturity? Correcting for Maturity Matters, Learning a Young Cohort's Own Timing Rarely Helps"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34991"
tags: ["标签成熟度", "漂移检测", "队列加权"]
---

# Drift or Immaturity? Correcting for Maturity Matters, Learning a Young Cohort's Own Timing Rarely Helps

指出近期标签未成熟会被误判为漂移，按成熟度加权可将分类错误降低73%和91%。

[阅读原文](https://arxiv.org/abs/2611.34991)

## 内容

arXiv:2611.34991v1 Announce Type: cross
Abstract: Many outcomes, such as loan defaults or startup exits, take years to arrive, so the labels of recent cohorts are provisional. Because outcomes not yet observed count as negatives, recent rates look low and are easily mistaken for drift. We show that adaptive windows that compare recent with older data (Lepski's method) and the ADWIN drift detector, fed provisional labels, get worse with more data, settling on the youngest and most biased cohort even when nothing changes. Weighting cohorts by their expected maturity, the share of outcomes already observed, removes this failure and, with known maturities, is minimax-optimal up to a logarithmic factor. When cohorts differ in how fast outcomes arrive, corrections that assume one timing curve, such as the chain ladder of insurance reserving, can report change in the wrong direction. A cohort's own timing is identified from one snapshot in principle, but not knowing it multiplies the asymptotic variance of a young cohort's estimated rate by a factor set by its maturity and the shape of its early events, not by sample size: for a typical timing curve, two years into a seven-year horizon, matching the precision of known timing needs 58 times more data. We test these ideas on 4.2 million mortgages, where our pre-registered comparison was not significant, and 1.9 million patent applications, and in a pre-registered replication on 1.4 million small-business loans and 3.9 million federal civil cases. Labels corrected for maturity cut classifier error by 73% and 91% in the replication. Cohort-specific timing gave no gain our pre-declared test could detect in any data set, and a standard competing-risks hazard model was at least as accurate as our step-by-step estimator on three of the four data sets. Correcting for maturity matters most, and a young cohort is better served by the timing of older cohorts than by an estimate of its own.
