---
title: "When Should AI Overturn a Human Decision? Controversy at the 2026 World Cup and a $\\sqrt{2/\\pi}$ Solution"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11819"
tags: ["人机决策", "VAR越位", "最大似然阈值"]
---

# When Should AI Overturn a Human Decision? Controversy at the 2026 World Cup and a $\sqrt{2/\pi}$ Solution

推导人类判断与AI测量冲突时的最大似然推翻阈值，以VAR越位为例给出显式解析式，定位为教学性论文。

[阅读原文](https://arxiv.org/abs/2611.11819)

## 内容

arXiv:2611.11819v1 Announce Type: new
Abstract: We study how to combine a human binary call (a referee's offside or onside decision) with an AI numerical measurement (VAR's estimate of an attacker's position relative to the offside line). We derive an explicit maximum-likelihood rule that determines when the referee's call should stand and when a conflicting VAR measurement should overturn it. Our model treats the true offside margin as fixed and unknown and assumes independent additive Gaussian errors in the human's perception and the AI measurement. When both errors have zero means and known standard deviations $\sigma\_H$ and $\sigma\_{AI}$, respectively, the reversal threshold is $\sqrt{2/\pi}\,\sigma^2\_{AI}/\sigma\_H$. An onside call is overturned precisely when VAR's measured offside margin exceeds this threshold---not merely because VAR places the attacker beyond the offside line. We also derive the rule when either source has a systematic bias. We prove that the maximum-likelihood estimate of the true margin exists and is unique, while the final binary decision requires only a threshold comparison, without computing that estimate numerically. We illustrate the rule through numerical examples and show how to estimate the error parameters from calibration data. The same analysis applies beyond soccer to binary classification problems in which a human call and an AI measurement satisfy the stated model. This paper is intended for educational purposes: we aim to illustrate how undergraduate students and advanced high school students familiar with basic probability and calculus can investigate research questions in AI and its applications.
