---
title: "Anytime-Valid PAC-Bayes Certificates for Adaptive Test-Time Scaling"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21241"
tags: ["PAC-Bayes", "测试时扩展", "风险证书"]
---

# Anytime-Valid PAC-Bayes Certificates for Adaptive Test-Time Scaling

为自适应测试时扩展提出随时有效PAC-Bayes-kl证书，GSM8K 25配方扫描中给出覆盖率100%的风险界。

[阅读原文](https://arxiv.org/abs/2611.21241)

## 内容

arXiv:2611.21241v2 Announce Type: replace-cross
Abstract: Tuning a test-time scaling pipeline by sweeping prompts, budgets, verifiers, and stopping rules on a single labeled calibration set invalidates fixed-recipe error bars for the winner. Across 25-recipe sweeps of gpt-4.1-mini on GSM8K, a nominal 95% Wilson upper bound for the selected recipe falls below its held-out risk in 22.5% of splits. Modeling each recipe as a stochastic predictor with random cost and a randomized recipe as a posterior $Q$ over recipes, we establish an anytime-valid PAC-Bayes-kl certificate from i.i.d. calibration data relative to an independently declared prior $P$. The bound holds simultaneously across all sample sizes, posteriors $Q \ll P$, and data-dependent stopping times at selection penalty $\mathrm{KL}(Q \Vert P)$, accommodating hierarchical recipe families and dyadic tail bounds for uncapped token costs. This penalty is fundamental: under independent Bernoulli losses, valid per-recipe certificates obey a Kraft inequality whose expected kl-radius is lower-bounded by the Shannon entropy of the reported recipe up to $O(\log n)$, while even unrestricted certificates pay $\log M - O(\log n)$ over $M$ exchangeable recipes. Because plurality voting concentrates exponentially on the generator's mode whether right or wrong, certifying accuracy requires ground-truth labels; the same large-deviation rate yields an oracle water-filling rule for compute allocation. On GSM8K, gpt-4.1-mini over budgets $\{1, 3, 5, 9\}$ achieves held-out risk 0.039 with a 95% certificate of 0.109, and empirical coverage holds across all 12,000 resplits of four sweeps.
