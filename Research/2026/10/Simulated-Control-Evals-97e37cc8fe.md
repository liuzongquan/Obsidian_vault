---
title: "Simulated Control Evals"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31593"
tags: ["SCE", "控制评估", "AI安全"]
---

# Simulated Control Evals

提出用语言模型模拟工具响应的模拟控制评估，在LinuxArena上安全预测RMSE为3.6个百分点，远优于BashArena的10.1。

[阅读原文](https://arxiv.org/abs/2610.31593)

## 内容

arXiv:2610.31593v1 Announce Type: new
Abstract: Control evaluations measure whether safeguards can prevent an AI model from causing undesired outcomes even when it is intentionally trying to do so. These evaluations typically use purpose-built control settings and extrapolate their results to a model's deployment. However, the effectiveness of safeguards in deployment can depend on features of environments and tasks that control settings do not represent. To broaden where control evaluations can be run, we introduce simulated control evaluations (SCEs), which use a language model to simulate tool responses in place of an environment. We evaluate SCEs on LinuxArena, where execution provides ground-truth outcomes. We compare SCE prediction errors with those from a separate control setting, BashArena, and with variation in control metrics within LinuxArena. For independently sampled evaluation and deployment task sets, SCEs predict safety with a root mean squared error of 3.6 percentage points across five monitors at a 5% audit budget, compared with 10.1 for BashArena. SCEs closely reproduce distributions of attack strategies, attacker reasoning, and monitor reasoning, with over tenfold lower KL divergence from execution than BashArena. SCEs explain 78-85% of the between-environment variance in attack success, monitor scores, and safety. This accuracy is sample efficient: SCEs predict safety with less error than BashArena using fewer than 5% as many task-pair draws as the deployment task set. Strategies discovered through simulation also improve monitor performance on held-out LinuxArena attacks, outperforming BashArena and approximately matching improvement from executed strategies. These results suggest that deployment-specific SCEs can be more predictive than control evaluations executed in separate control settings.
