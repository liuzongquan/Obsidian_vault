---
title: "Drift or Immaturity? Correcting for Maturity Matters; Learning a Young Cohort's Own Speed Rarely Helps"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34991"
tags: ["成熟度校正", "漂移检测", "队列标签"]
---

# Drift or Immaturity? Correcting for Maturity Matters; Learning a Young Cohort's Own Speed Rarely Helps

指出近期队列标签未成熟会被误判为漂移，按期望成熟度加权可消除该偏差，并在420万抵押贷款与140万小企业贷款上验证。

[阅读原文](https://arxiv.org/abs/2611.34991)

## 内容

arXiv:2611.34991v2 Announce Type: replace-cross
Abstract: Many outcomes, such as loan defaults or startup exits, take years to arrive, so recent cohorts' labels are provisional. Because outcomes not yet observed count as negatives, recent rates look low and are easily mistaken for drift, yet drift detectors and adaptive windows assume final labels. We show that adaptive training windows (Lepski's method) and the ADWIN drift detector, fed provisional labels, get worse with more data, settling on the youngest and most biased cohort even when nothing changes. Weighting cohorts by their expected maturity, the share of outcomes already observed, removes this failure and, with known maturities, is minimax-optimal up to a log factor. When cohorts differ in how fast outcomes arrive (their speed), corrections that assume one timing curve, such as the chain ladder of insurance reserving, can report change in the wrong direction. A cohort's own speed is identified from one snapshot in principle, but not knowing it multiplies the asymptotic variance of a young cohort's estimated rate by a factor set by its maturity, not sample size: with Weibull timing, two years into a seven-year horizon, matching the precision of a known speed needs 58 times more data. We test these ideas on 4.2 million mortgages and 1.9 million patent applications, and in a pre-registered replication on 1.4 million small-business loans and 3.9 million federal civil cases. In the replication, maturity-corrected labels cut the error of classifiers' predicted cohort rates by 73% and 91%. Cohort speeds gave no significant gain in any data set (a 15% gain was ruled out only on small-business loans). A standard competing-risks hazard model beat our step-by-step estimator on patents and civil cases and was about as accurate on mortgages and, as registered, small-business loans. In our experiments, correcting for maturity matters most; estimating a young cohort's own speed rarely helps.
