---
title: "Separating Injection Presence from Executor Compromise in Residual-Stream Probes of Multi-Agent LLM Pipelines"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04649"
tags: ["提示注入", "残差探针", "多Agent管线"]
---

# Separating Injection Presence from Executor Compromise in Residual-Stream Probes of Multi-Agent LLM Pipelines

区分注入存在、传播与执行三阶段，用残差流探针检测注入AUROC可达0.94，但检测并不等于预测执行。

[阅读原文](https://arxiv.org/abs/2612.04649)

## 内容

arXiv:2612.04649v1 Announce Type: cross
Abstract: Indirect prompt injections pose a security risk due to their ability to enter an agent's context and propagate between agents, resulting in unauthorized tool calls. We argue that presence, propagation, and execution constitute distinct attack phases. Existing attack-success metrics fail to distinguish among these phases and may therefore be misleading. This work tests whether a probe that identifies the presence of an injection reliably predicts execution. We conduct a factorial analysis of Qwen3-32B in a pipeline consisting of a planner, worker, and executor, using a simulated tool, covering 108 injected trajectories drawn from 27 documents, alongside matched clean trajectories. A third hop cuts execution roughly threefold in Qwen3-32B without diminishing propagation. The executor does not receive the injected document, yet a supervised residual-stream probe at the executor reliably detects injections (AUROC 0.91 to 0.94), though performance declines with delegation depth. However, detecting an injection is not the same as predicting whether the injection will be executed. Design factors alone predict which propagated injections are executed (AUROC = 0.898), and addition of the probe only slightly improves this (0.914). A stress test of 1,296 trajectories across three models (Qwen3-32B, Qwen3.5-27B, and Qwen3.5-9B) confirms that greater delegation depth and the removal of authority cues lower execution in every model. The extent to which model activations provide information beyond the experimental conditions varies across models, suggesting that probe-based monitors should be evaluated on their ability to predict unauthorized actions rather than solely on their ability to detect injections.
