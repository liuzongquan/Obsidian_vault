---
title: "SWE-Critix: Post-Training Generalist Verifiers for Assessing Coding-Agent Trajectories"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13356"
tags: ["SWE-Critix", "验证器", "编码智能体"]
---

# SWE-Critix: Post-Training Generalist Verifiers for Assessing Coding-Agent Trajectories

提出SWE-Critix后训练流水线训练通用编码智能体轨迹验证器，结合SFT与RL训练30B模型，分类准确率从基线的57%提升至RL后的78%。

[阅读原文](https://arxiv.org/abs/2610.13356)

## 内容

arXiv:2610.13356v1 Announce Type: new
Abstract: Coding agents are increasingly deployed for end-to-end software engineering tasks, where a readily available oracle evaluator that defines the success criteria is often absent. This motivates verifications for coding agents that can reliably judge and explain their behavior. However, verification is non-trivial as coding agents are increasingly capable of solving long-horizon software engineering tasks. Their execution trajectories can be extremely long, containing hundreds of iterative interactions with code repositories and external tools. Existing verifiers either rely on general-purpose LLMs without specialized training or train dedicated critics that predominantly focus on producing scalar rewards, highlighting the relatively limited exploration of training-based generalist verification. We introduce SWE-Critix, a post-training pipeline for training generalist verifiers of coding-agent trajectories. Given a task and its execution trajectory, the learned verifier predicts the completion label and generates a natural-language analysis that explains its judgment. Our pipeline combines supervised fine-tuning (SFT) with reinforcement learning (RL) and trains a series of 30B models on trajectories from CodeForge-Preview. On a held-out test set, SWE-Critix improves classification accuracy from 57% for the base Qwen3-30B-A3B reasoning model to 66% after SFT and 78% after RL. We release our models, datasets, and training code to facilitate further research.
