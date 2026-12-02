---
title: "Within-task hazards of AI agents: what time-horizon curves, repeated runs and step-level outcomes can identify"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32415"
tags: ["时间跨度曲线", "重复运行", "任务内风险"]
---

# Within-task hazards of AI agents: what time-horizon curves, repeated runs and step-level outcomes can identify

论证log-logistic时间跨度曲线无法识别任务内风险下降，需重复运行与前缀假设，并通过四项预注册实验验证步长请求影响配对准确率。

[阅读原文](https://arxiv.org/abs/2611.32415)

## 内容

arXiv:2611.32415v2 Announce Type: replace-cross
Abstract: An AI agent's time horizon is read off a curve: the probability that the agent completes a task, plotted against the time a human needs for it. Survival fits to this curve have been read as showing that agents' failure hazard declines within a task, which the curve cannot support: every log-logistic horizon curve with slope beta <= 1 is a mixture of constant-hazard curves, and in a proportional-hazards frailty model every within-task Weibull shape k >= beta produces the same curve. With conditionally independent runs, repeated runs restore identification within that model: the probability that two runs both succeed is the single-run curve shifted by 1/k on the log2 time axis. Reading the result as a within-task hazard, however, needs a prefix assumption: a task's first steps must be as hard as when they are the whole task. End-of-task data cannot detect a violation of this assumption whenever they are compatible with it, whatever the estimator. Outcomes at a fixed checkpoint, on tasks with comparable prefixes, make it testable, and running the same instance at two lengths gives an exact paired test of the instance-level null. On a step-checkable task, in four preregistered experiments on independent instances with two open reasoning models from different families, asking for twice as many steps lowered average paired accuracy on the common first steps each time. Longer lists in the prompt were the largest part of the effect in point estimate on both models (144 more input tokens on the first; about half on the second). With the lists fixed, asking for more steps (which also drops an added instruction) had small point estimates on the first model and a positive effect on the second, even excluding unparsable runs. On the first model, a frailty correction from concurrent work gives shape intervals above within-run ones. We also reanalyse METR's run-level data under stated assumptions.
