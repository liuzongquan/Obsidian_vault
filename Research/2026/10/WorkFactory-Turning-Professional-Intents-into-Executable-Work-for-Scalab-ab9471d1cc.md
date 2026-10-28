---
title: "WorkFactory: Turning Professional Intents into Executable Work for Scalable Agent Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 86
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37161"
tags: ["WorkFactory", "专业任务", "Agent训练"]
---

# WorkFactory: Turning Professional Intents into Executable Work for Scalable Agent Training

WorkFactory从职业意图构建可执行任务，生成11.2万任务并微调Qwen得到WorkPilot。

[阅读原文](https://arxiv.org/abs/2610.37161)

## 内容

arXiv:2610.37161v1 Announce Type: new
Abstract: Scaling supervised training for working agents requires diverse professional tasks that yield reliable expert demonstrations. However, missing or inconsistent task information can obstruct teacher execution and weaken the resulting supervision. We propose WorkFactory, a scalable framework for constructing coherent and executable professional tasks. Starting from professional intents, information-level planning builds an information support graph to guide task instantiation, explicitly representing the dependencies and locations of information required for the intended outputs. Probe executions then identify support failures and guide repairs while preserving the intended work. We construct 112,686 tasks spanning 612 occupations and use the collected teacher trajectories to fine-tune Qwen models at 4B, 27B, and 35B-A3B scales, yielding the WorkPilot family. All three models improve over their respective base models across four professional-work benchmarks, with WorkPilot-35B-A3B improving from 879 to 1565 Elo on GDPval-AA v2.1. Scaling analyses reveal model-dependent diminishing returns, with execution length first increasing and then decreasing. Controlled component analyses show that planning and repair reduce probe-diagnosed task environment defects and improve downstream performance. The data and models are available at https://github.com/IQuestLab/WorkFactory.
