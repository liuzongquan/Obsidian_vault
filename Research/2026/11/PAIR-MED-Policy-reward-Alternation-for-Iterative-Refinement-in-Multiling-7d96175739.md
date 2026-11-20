---
title: "PAIR-MED: Policy-reward Alternation for Iterative Refinement in Multilingual Medical Reasoning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25446"
tags: ["PAIR-MED", "医疗推理", "多语言RL"]
---

# PAIR-MED: Policy-reward Alternation for Iterative Refinement in Multilingual Medical Reasoning

策略与过程奖励模型交替训练，12种语言医疗推理平均准确率较Qwen主干提升3.01-7.47%。

[阅读原文](https://arxiv.org/abs/2611.25446)

## 内容

arXiv:2611.25446v1 Announce Type: new
Abstract: Large language models demonstrate strong medical question-answering capabilities, yet reasoning performance remains uneven across languages. Process reward models (PRMs) provide step-level feedback for improving reasoning, but a fixed PRM may become increasingly misaligned with the trajectory distribution of an evolving policy during reinforcement learning, thereby reducing the reliability of its supervision. We propose a policy--reward alternating training framework that jointly adapts a medical PRM and optimizes a multilingual reasoning policy. Following supervised initialization, the current policy generates multilingual trajectories to update the PRM, which then provides process-level rewards for the next policy update. Medical step supervision maintains the PRM's medical foundation, while process, outcome, and language-related rewards guide policy learning. We develop multilingual medical PRMs (PAIR-PRM) and reasoning models (PAIR-MED) at 8B and 9B scales across 12 languages. On the medical subsets of Global-MMLU and MMLU-ProX, our models improve average accuracy by 3.01--7.47% over their corresponding Qwen backbones. On CUREMED-BENCH, PAIR-MED-9B improves the joint language consistency and logical accuracy metric by 12.88% and 7.45% over baselines for in-domain and out-of-domain languages. Further analyses examine PRM adaptation, multilingual reasoning quality, and the contributions of individual training components.
