---
title: "Incentivizing Tool-Use Reinforcement Learning for Post-Arrival Emergency Care Prediction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21449"
tags: ["TIR-EC", "工具调用", "急诊预测"]
---

# Incentivizing Tool-Use Reinforcement Learning for Post-Arrival Emergency Care Prediction

论文提出 TIR-EC 工具集成强化学习框架，以树模型教师提供奖励与风险目标，4B 模型在三项临床预测任务上宏观 F1 最高。

[阅读原文](https://arxiv.org/abs/2610.21449)

## 内容

arXiv:2610.21449v1 Announce Type: new
Abstract: Large language models (LLMs) can reason over both structured measurements and free-text records, which makes them attractive for emergency department (ED) prediction. However, most existing LLMs still fall short of conventional ML methods like trees on EHR-based prediction tasks. Our controlled analysis traces this gap to two weaknesses: LLMs do not select informative features, and they misjudge what numerical values imply for risk even when given the right features. We propose TIR-EC, a tool-integrated reinforcement learning framework that addresses both. TIR-EC exposes EHR feature groups as tools the LLM can call. It trains the LLM with rewards from a gradient-boosted tree teacher, which provides a reference set of informative tools and a graded risk target. TIR-EC also distills task-specific clinical skills into the model weights through a reverse curriculum that gradually removes the skills from the prompt during RL process. Evaluation on three clinical prediction tasks shows that our 4B agent achieves the highest macro F1 of all compared models, outperforms conventional ML baselines, and is competitive with much larger frontier LLMs. Further analysis shows that TIR-EC selects more useful evidence with fewer tool calls and combines measurements more effectively.
