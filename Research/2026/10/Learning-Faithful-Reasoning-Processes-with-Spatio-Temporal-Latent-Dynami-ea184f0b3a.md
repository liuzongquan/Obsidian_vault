---
title: "Learning Faithful Reasoning Processes with Spatio-Temporal Latent Dynamics for Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.26893"
tags: ["GeoFaith", "过程正则", "GRPO"]
---

# Learning Faithful Reasoning Processes with Spatio-Temporal Latent Dynamics for Large Language Models

用隐状态末态不确定性与预测熵动态作过程正则注入GRPO，无需步骤级标注即提升推理准确率。

[阅读原文](https://arxiv.org/abs/2605.26893)

## 内容

arXiv:2605.26893v2 Announce Type: replace
Abstract: Chain-of-Thought (CoT) reasoning has significantly enhanced the reasoning capabilities of large language models (LLMs). However, existing reinforcement learning methods primarily optimize outcome-level rewards, providing limited supervision over the reasoning process. As a result, models may produce shortcut-prone or unstable reasoning trajectories even when the final answer is correct. We propose GeoFaith, a spatio-temporal latent dynamics framework for learning faithful reasoning processes without process reward models. GeoFaith combines final-state latent uncertainty, which measures whether a completed trajectory lies in a well-supported manifold region, with predictive-entropy dynamics, which penalize abnormal uncertainty patterns such as premature collapse, oscillation, and prolonged uncertainty. These signals are incorporated as process regularization into GRPO, jointly optimizing answer correctness and reasoning quality without step-level process annotations. Experiments show that GeoFaith consistently improves reasoning accuracy, produces more efficient reasoning trajectories, and outperforms both outcome-only reinforcement learning and process-supervision baselines.
