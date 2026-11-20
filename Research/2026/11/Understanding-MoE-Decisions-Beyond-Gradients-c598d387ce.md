---
title: "Understanding MoE Decisions Beyond Gradients"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26075"
tags: ["MoE可解释性", "专家路由", "梯度方法"]
---

# Understanding MoE Decisions Beyond Gradients

指出梯度方法无法捕捉MoE替换专家引发的路由切换效应，提出预测器将答案分数变化预测误差降低60%和47%。

[阅读原文](https://arxiv.org/abs/2611.26075)

## 内容

arXiv:2611.26075v1 Announce Type: new
Abstract: Understanding a language model's decision requires knowing how its internal computations affect its preference between answers. Gradient-based methods estimate this influence by predicting the effect of changing those computations. In mixture-of-experts (MoE) models, replacing one expert can change which experts later layers select. Those switches can alter the answer scores in ways that derivatives do not capture. We introduce a predictor that uses the model's own expert outputs and selection rules to estimate these extra effects, then adds them to a second-order prediction. Across questions from three benchmarks, our method reduces the error in predicting answer-score changes by 60\% on Qwen3.6 and 47\% on Gemma4, relative to a multistep baseline using gradients and second derivatives.
