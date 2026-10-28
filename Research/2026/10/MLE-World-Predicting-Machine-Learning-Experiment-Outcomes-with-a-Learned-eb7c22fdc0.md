---
title: "MLE-World: Predicting Machine Learning Experiment Outcomes with a Learned World Model"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37175"
tags: ["MLE-World", "世界模型", "Qwen3.5-4B"]
---

# MLE-World: Predicting Machine Learning Experiment Outcomes with a Learned World Model

提出Qwen3.5-4B微调的世界模型MLE-World预测ML程序终端输出与置信度，17个MLE-bench Lite任务上匹配77.9%留出程序并提升TTS性能。

[阅读原文](https://arxiv.org/abs/2610.37175)

## 内容

arXiv:2610.37175v1 Announce Type: cross
Abstract: AI research agents can propose, execute, and improve programs that solve machine learning tasks. However, executing each candidate program requires training and evaluating ML models, limiting how many candidates an agent can explore at each step. We introduce MLE-World, a world model finetuned from Qwen3.5-4B that predicts a program's terminal output (error traces, training logs, and validation scores) from its code and data description without executing it, together with a confidence score estimating the prediction's correctness. Because a prediction costs one inference call rather than a training run, MLE-World makes test time scaling (TTS) affordable for these agents. We build five TTS policies, guided by MLE-World, that compare several candidates per step by their predicted outputs: Sequential revision, Best-of-N, Pairwise judging, Fusion, and a UCB style rule that also adds an exploration bonus from this confidence score. Since predictions can be wrong, we run a candidate for real only when its confidence score is low. On 17 MLE-bench Lite tasks, MLE-World matches the real terminal output on 77.9% of held out programs, versus 41.1% for much larger prompted models. MLE-World guided TTS achieves up to 22.1% higher observed mean performance than the agent without a world model, with less real execution. Project webpage: https://mle-world.github.io/.
