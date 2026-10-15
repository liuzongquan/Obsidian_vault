---
title: "REWIND: Uncertainty-Guided Trajectory Repair for Test-Time Reasoning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19561"
tags: ["REWIND", "熵引导修复", "测试时推理"]
---

# REWIND: Uncertainty-Guided Trajectory Repair for Test-Time Reasoning

发现错误响应的token熵显著高于正确响应，提出免训练控制器REWIND用熵动态定位并重生成后缀，在三个模型家族五个基准上比最强基线提升0.51-10.00个百分点。

[阅读原文](https://arxiv.org/abs/2610.19561)

## 内容

arXiv:2610.19561v1 Announce Type: new
Abstract: An early mistake in the generated reasoning can constrain all subsequent reasoning. Repeated-generation methods, like MCMC-based approaches, attempt to improve output quality by sampling multiple generations, but their effectiveness can be limited by randomly selecting where to regenerate. On MATH500 with Qwen2.5-Math-7B, we find that incorrect responses have substantially higher mean token entropy than correct responses, with an average within-question relative increase of approximately 112%, suggesting that entropy can signal reasoning errors. Motivated by this finding, we introduce REWIND, a training-free controller that uses entropy dynamics to propose targeted suffix regenerations. Across three model families and five benchmarks, REWIND outperforms all baselines, with gains of 0.51-10.00 percentage points over the strongest baseline. These results demonstrate the effectiveness of targeted, uncertainty-guided trajectory repair across models and tasks. Our code is available at https://anonymous.4open.science/r/rewind-D310.
