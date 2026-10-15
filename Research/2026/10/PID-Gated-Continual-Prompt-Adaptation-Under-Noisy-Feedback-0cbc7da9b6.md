---
title: "PID-Gated Continual Prompt Adaptation Under Noisy Feedback"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16129"
tags: ["PID门控", "提示适应", "噪声反馈"]
---

# PID-Gated Continual Prompt Adaptation Under Noisy Feedback

提出受PID启发的门控机制调度提示更新，在漂移任务和噪声反馈下取得更优性能与调用预算权衡。

[阅读原文](https://arxiv.org/abs/2610.16129)

## 内容

arXiv:2610.16129v1 Announce Type: cross
Abstract: Deploying LLM agents in non-stationary environments requires continually revising their instructions as the task drifts, yet rewriting after every reported mistake can turn noisy feedback into persistent errors. This raises an often-overlooked scheduling question in prompt adaptation: when should feedback trigger a lasting instruction update, and at what editor-call cost? Taking inspiration from proportional-integral-derivative (PID) control, we introduce a family of lightweight gates that react to the current error, accumulate evidence over time, and roll back deterioration after an edit. We benchmark these gates against both simple baselines and advanced prompt optimizers (TextGrad and GEPA), over a diverse suite of drifting tasks, LLM parameter sizes, feedback-noise levels, and random seeds. PID-gated continual prompt adaptation yields a more favorable Pareto trade-off between task performance (high accuracy, low error) and editor-call budget than the baselines considered, pointing to control-theoretic scheduling as a simple, general tool for robust prompt adaptation under unreliable feedback.
