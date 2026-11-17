---
title: "Debate as Reward: A Multi-Agent Reward System for Scientific Ideation via RL Post-Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.16723"
tags: ["Debate as Reward", "科学创意", "RL后训练"]
---

# Debate as Reward: A Multi-Agent Reward System for Scientific Ideation via RL Post-Training

提出多智能体辩论式奖励函数抑制奖励作弊，用无偏GRPO优化科学创意生成，专家评估新颖性与可行性优于基线。

[阅读原文](https://arxiv.org/abs/2604.16723)

## 内容

arXiv:2604.16723v2 Announce Type: replace
Abstract: Large Language Models (LLMs) have demonstrated potential in automating scientific ideation, yet current approaches relying on iterative prompting or complex multi-agent architectures often suffer from hallucination or computational inefficiency. A critical bottleneck in applying Reinforcement Learning (RL) to this open-ended domain is reward hacking---where models exploit imperfect evaluation proxies to maximize scores without producing genuine scientific innovation. To address these limitations, we propose an RL framework explicitly tailored for high-quality scientific idea generation. We propose the first multi-agent reward function designed to serve as a judge, decoupling methodological validation from implementation details while providing strict binary rewards that are robust to reward hacking. To effectively optimize against this sparse signal, we utilize an unbiased variant of Group Relative Policy Optimization to mitigate artificial length bias. We ground our training in a curated dataset of problem-solution pairs extracted from ICLR 2024 and NeurIPS 2025 proceedings. Experiments demonstrate that our framework significantly outperforms state-of-the-art baselines across expert-evaluated metrics of novelty, feasibility, and effectiveness.
