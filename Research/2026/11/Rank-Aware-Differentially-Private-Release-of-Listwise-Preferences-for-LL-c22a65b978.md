---
title: "Rank-Aware Differentially Private Release of Listwise Preferences for LLM Alignment"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.37682"
tags: ["本地差分隐私", "列表式偏好", "RAEM"]
---

# Rank-Aware Differentially Private Release of Listwise Preferences for LLM Alignment

提出秩感知指数机制，把列表式偏好隐私化为低敏感度二值划分，在同等隐私预算下优于LDP基线。

[阅读原文](https://arxiv.org/abs/2610.37682)

## 内容

arXiv:2610.37682v2 Announce Type: replace-cross
Abstract: Listwise preference feedback offers richer supervision for large language model (LLMs) alignment than pairwise comparisons, but a full ranking also reveals more sensitive user preferences. Existing privacy-preserving alignment methods focus mainly on pairwise feedback, while listwise alignment under local differential privacy (LDP) remains unexplored. Extending LDP to this listwise domain raises a critical challenge: the high sensitivity of the full ranking space demands excessive noise, neutralizing the benefits of listwise supervision. To address this challenge, we analyze the interaction between supervision granularity and privacy noise in downstream training, and introduce a rank-aware exponential mechanism that privatizes listwise preference data into a low-sensitivity granularity suitable for downstream alignment. The mechanism leverages ranking information to sample a fixed-size binary partition, concentrating the noise near borderline items instead of perturbing all items uniformly as randomized response (RR) does. Empirical evaluations on downstream LLM alignment tasks show that our mechanism consistently outperforms existing LDP baselines at matched privacy budgets. The code is available at https://github.com/tdsai-lab/RAEM.
