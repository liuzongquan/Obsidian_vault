---
title: "Optimal Experiments for Partial Causal Effect Identification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.06993"
tags: ["实验选择", "效力", "NP难"]
---

# Optimal Experiments for Partial Causal Effect Identification

将最优实验子集选择形式化为max-potency问题并证明NP难，提出两种图剪枝准则去掉50-88%候选。

[阅读原文](https://arxiv.org/abs/2605.06993)

## 内容

arXiv:2605.06993v3 Announce Type: replace
Abstract: Causal queries are often only partially identifiable from observational data, and experiments that could tighten the resulting bounds are typically costly. We study the problem of selecting, prior to observing experimental outcomes, a cost-constrained subset of experiments that maximally tightens bounds on a target query. We formalize this as the max-potency problem, where epistemic potency measures the worst-case reduction in bound width guaranteed by an experiment, and show that this problem is NP-hard via a reduction from 0-1 knapsack. Building on the polynomial-programming framework of Duarte et al. (2023), we give a general procedure for evaluating epistemic potency in discrete settings. To control the super-exponential search space, we introduce two graphical pruning criteria that depend only on the causal graph and the query: a novel path-interception rule that exploits district structure to certify zero potency in linear time, and an identifiability check based on the ID algorithm. On Erdos-Renyi random graphs and 11 bnlearn benchmark networks, the two criteria together prune 50-88% of candidate experiments on average without solving a single polynomial program. For the general subset search, we show that ID-pruned experiments are combinatorially inert, yielding a super-exponential reduction in the number of subsets evaluated. We close with an end-to-end demonstration on observational NHANES data, selecting optimal experiments for estimating the effect of physical activity on diabetes.
