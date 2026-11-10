---
title: "TACT: Mitigating Overthinking and Overacting in Coding Agents via Activation Steering"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.05980"
tags: ["TACT", "激活引导", "SWE-bench"]
---

# TACT: Mitigating Overthinking and Overacting in Coding Agents via Activation Steering

提出TACT，在残差流上检测并纠正编码Agent的过度思考与过度行动，SWE-bench Verified等平均解决率提升约5个百分点、步数减26%。

[阅读原文](https://arxiv.org/abs/2605.05980)

## 内容

arXiv:2605.05980v2 Announce Type: replace
Abstract: When language model agents tackle complex software engineering tasks, they often degrade over long trajectories, which we define as \*agent drift\*. We focus on two recurring failure modes \*overthinking\* and \*overacting\*, i.e., where the agent repeatedly reasons over information it already has, and where it issues tool calls without integrating recent observations or acquiring new evidence. In this paper, we introduce TACT (Think-Act Calibration via activation Steering), to detect and mitigate agent drift in the residual stream before it surfaces as a behavioral failure. In specific, we label trajectory steps as overthinking, overacting, or calibrated, and find that their hidden states can separate linearly along two \*drift axes\*, pointing from calibrated behavior toward each failure mode (AUC $\approx$ 0.9). To mitigate agent drift, we project each step's activation onto these axes at test time and pull drifted ones back toward the calibrated region. Experiments show that TACT outperforms unsteered baselines across SWE-bench Verified, Terminal-Bench 2.0, and CLAW-Eval, lifting average resolve rate by $+5.8$ pp on Qwen3.5-27B and $+4.8$ pp on Gemma-4-26B-A4B-it while cutting steps-to-resolve by up to $26\%$. These gains frame agent drift as a steerable direction in the residual stream, and position TACT as a viable handle for reliable long-horizon agents.
