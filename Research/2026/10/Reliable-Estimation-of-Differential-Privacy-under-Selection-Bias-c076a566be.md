---
title: "Reliable Estimation of Differential Privacy under Selection Bias"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27021"
tags: ["差分隐私", "选择偏差", "隐私审计"]
---

# Reliable Estimation of Differential Privacy under Selection Bias

指出隐私审计中成员推断攻击存在选择偏差致下界高估，统计校正后违规率恢复名义水平。

[阅读原文](https://arxiv.org/abs/2610.27021)

## 内容

arXiv:2610.27021v1 Announce Type: cross
Abstract: Statistical privacy audits are essential for verifying the theoretical privacy guarantees of differentially private (DP) mechanisms. Auditors typically use Membership Inference Attacks (MIAs) to estimate a lower bound on the true privacy leakage of DP mechanisms at a specified confidence level, which should not exceed the theoretical privacy upper bound guaranteed by DP. However, we found that many auditing implementations in prior work introduce a selection bias when running MIAs, which leads to statistically invalid and overestimated lower bounds. Because most audits are not tight, this bias has thus far gone unnoticed: the estimated lower bounds remained well below the theoretical upper bounds. Nevertheless, accurately evaluating this lower bound is critical, as a flawed statistical assessment could lead to false alarms on correct mechanisms or an incorrect evaluation of the guarantee's tightness. This work employs tools from the statistical literature to correct this bias. We present an overview of the different correction methods and assess their respective advantages. Furthermore, we perform a comprehensive re-analysis of results returned by prior audit implementations and show that without statistical correction, these audits violate the theoretical upper bounds up to four times more often than their claimed confidence level implies. With correction applied, the resulting lower bounds are statistically valid, and violations occur at no more than the nominal rate.
