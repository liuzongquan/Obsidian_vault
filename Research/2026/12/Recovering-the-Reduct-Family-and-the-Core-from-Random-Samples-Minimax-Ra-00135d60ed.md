---
title: "Recovering the Reduct Family and the Core from Random Samples: Minimax Rates and an Unbounded Separation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38610"
tags: ["粗糙集", "极小极大率", "样本复杂度"]
---

# Recovering the Reduct Family and the Core from Random Samples: Minimax Rates and an Unbounded Separation

证明随机样本下恢复约简族与核的极小极大率由两个加权覆盖半径决定，且两者样本需求差距可无界。

[阅读原文](https://arxiv.org/abs/2611.38610)

## 内容

arXiv:2611.38610v1 Announce Type: cross
Abstract: Reducts and the core are usually computed from a decision table as if the table were the population. When the table is a random sample, an exactly computed reduct family can differ from the population family, because rare configurations may carry some of its defining distinctions. This paper asks how many observations are needed to recover the population reduct family and its intersection, the core, under finite support and deterministic labels. For model classes given by structural zeros and probability floors, we prove that two weighted cover radii determine the minimax rates of both targets, up to constants depending only on the number of attributes. The radii can be computed before data are collected. Rare conflicts at Hamming distance one limit the core; rare conflicts at any distance limit the family. For a single population, the masses of minimum vertex covers of witness graphs give the exact error exponents of the plug-in estimators. Core recovery is never harder than family recovery, and the gap can be unbounded. In a class of three populations with a rare configuration of mass $\varepsilon$, the core needs a number of observations independent of $\varepsilon$, whereas every family estimator needs at least order $\log(1/\delta)/\varepsilon$. An attribute in the empirical core is never a false positive, whereas the empirical family can stay wrong until its rare witnesses are observed. Exact computation and simulation agree with the formulas, but a study of seven finite empirical populations, specified in advance, found no non-degenerate instance, so prevalence in observational data remains open.
