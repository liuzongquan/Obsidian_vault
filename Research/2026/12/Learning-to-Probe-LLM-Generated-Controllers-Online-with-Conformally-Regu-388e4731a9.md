---
title: "Learning to Probe LLM-Generated Controllers Online with Conformally Regularized Data Sampling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40112"
tags: ["CERES", "MPC", "共形推断"]
---

# Learning to Probe LLM-Generated Controllers Online with Conformally Regularized Data Sampling

提出CERES采样方法在线学习检测LLM生成MPC控制器的闭环性能幻觉，给出后悔界与覆盖性界。

[阅读原文](https://arxiv.org/abs/2611.40112)

## 内容

arXiv:2611.40112v2 Announce Type: replace-cross
Abstract: Large language models (LLMs) are increasingly deployed in robot control, but syntactically valid outputs could produce closed-loop behavior inconsistent with task objectives. We study a performance predictor that sample-efficiently learns to detect such control-relevant hallucinations in LLM-generated model predictive control. Since closed-loop performance evaluations require costly simulation or hardware rollouts, we introduce conformal entropy-regularized excitation sampling (CERES), which selectively samples evaluations to enhance the predictor accuracy. CERES favors evaluations that expand the sampled feature space and have low prediction nonconformity scores among K-nearest previously evaluated prompts. As new evaluations are observed, least-squares adaptation updates the predictor online, with dynamically tuned adaptive conformal inference calibrating prediction uncertainty to maintain the target coverage. We establish (i)~regret bounds for the prediction and calibration under such adaptation, (ii)~coverage and entropy bounds validating the K-nearest approximation of local uncertainty, and (iii)~finite-sample bounds on the informativeness of CERES-selected evaluations. CERES extends to parallel evaluation across heterogeneous robots through robot-specific prompt constraints. Experiments on nonlinear control tasks and four robotic platforms demonstrate (i)--(iii) empirically, with CERES outperforming baselines while requiring fewer closed-loop evaluations. In multi-robot settings, CERES achieves a 9\% MSE reduction and a 60\% relative $R^2$ increase within 11 and 9 online adaptations, respectively.
