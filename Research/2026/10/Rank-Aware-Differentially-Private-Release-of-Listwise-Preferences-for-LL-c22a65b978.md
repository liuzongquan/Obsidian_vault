---
title: "Rank-Aware Differentially Private Release of Listwise Preferences for LLM Alignment"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37682"
tags: ["差分隐私", "listwise偏好", "LLM对齐"]
---

# Rank-Aware Differentially Private Release of Listwise Preferences for LLM Alignment

提出rank-aware指数机制，在本地差分隐私下发布listwise偏好数据用于LLM对齐，优于现有LDP基线。

[阅读原文](https://arxiv.org/abs/2610.37682)

## 内容

arXiv:2610.37682v1 Announce Type: cross
Abstract: Listwise preference feedback offers richer supervision for large language model (LLMs) alignment than pairwise comparisons, but a full ranking also reveals more sensitive user preferences. Existing privacy-preserving alignment methods focus mainly on pairwise feedback, while listwise alignment under local differential privacy (LDP) remains unexplored. Extending LDP to this listwise domain raises a critical challenge: the high sensitivity of the full ranking space demands excessive noise, neutralizing the benefits of listwise supervision. To address this challenge, we analyze the interaction between supervision granularity and privacy noise in downstream training, and introduce a rank-aware exponential mechanism that privatizes listwise preference data into a low-sensitivity granularity suitable for downstream alignment. The mechanism leverages ranking information to sample a fixed-size binary partition, concentrating the noise near borderline items instead of perturbing all items uniformly as randomized response (RR) does. Empirical evaluations on downstream LLM alignment tasks show that our mechanism consistently outperforms existing LDP baselines at matched privacy budgets. The code is available at https://github.com/tdsai-lab/RAEM.
