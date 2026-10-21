---
title: "When Does Feedback Help? Auditing Learned Voltage-Clamp Experimental Design"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 63
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27632"
tags: ["电压钳实验", "反馈利用", "RL审计"]
---

# When Does Feedback Help? Auditing Learned Voltage-Clamp Experimental Design

论文审计两个合成电压钳任务的学习型控制器，发现策略重复固定协议且未真正利用反馈。

[阅读原文](https://arxiv.org/abs/2610.27632)

## 内容

arXiv:2610.27632v1 Announce Type: new
Abstract: A learned scientific controller can outperform a misspecified planner without benefiting from feedback. We audit two synthetic voltage-clamp tasks with a training-selected fixed protocol, current masking, a Bayesian reference, and an excluded target. Five recurrent policies repeat one fixed protocol in all 1,200 off-grid rollouts; masking current changes no decision. In a crossed four-hypothesis task, a fixed diagnostic pulse is followed by one learned choice. Policies then use the first current, but tie a correctly specified Bayesian controller, and a fitted threshold reproduces the learned actions without being that controller. The excluded-target prediction gain is $4.6991\times10^{-6}$ nats per sample. Feedback use and protocol quality are separate tests. These cases establish neither biological discovery nor general RL superiority.
