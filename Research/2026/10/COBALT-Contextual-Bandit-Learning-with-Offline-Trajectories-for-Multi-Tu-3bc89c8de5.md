---
title: "COBALT: Contextual Bandit Learning with Offline Trajectories for Multi-Turn Code Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.03806"
tags: ["COBALT", "离线轨迹", "多轮代码生成"]
---

# COBALT: Contextual Bandit Learning with Offline Trajectories for Multi-Turn Code Generation

提出COBALT，用离线多轮轨迹做上下文老虎机学习，LiveCodeBench上最高提升9.0个Pass@1点。

[阅读原文](https://arxiv.org/abs/2602.03806)

## 内容

arXiv:2602.03806v2 Announce Type: replace-cross
Abstract: Training large language models (LLMs) for multi-turn code generation typically relies on online reinforcement learning (RL), in which models learn from repeatedly generated online rollouts. Although effective, online RL can be costly and unstable. In this paper, we present contextual bandit learning with offline trajectories (COBALT), a simple method that reuses offline multi-turn trajectories to efficiently train LLMs for multi-turn code generation. Building on the observation that multi-turn code generation is a one-step recoverable Markov decision process, COBALT first collects code generation trajectories using a reference LLM and divides them into partial trajectories. Then, during online bandit learning, the LLM is trained to complete each partial trajectory through single-step code generation. On LiveCodeBench, COBALT substantially improves R1-Distill 8B and Qwen3 8B by up to 9.0 and 6.2 absolute Pass@1 points and matches the performance of two multi-turn online RL baselines using GRPO and VeRPO. We also perform a perturbation-based analysis of in-context reward hacking and show that Cobalt can improve robustness to misleading execution feedback. Overall, our results demonstrate that Cobalt is a promising solution for multi-turn code generation. Our code and data are available at https://github.com/OSU-NLP-Group/cobalt.
