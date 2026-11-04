---
title: "LLMs as MDP Designers: A Dependency-Aware Agentic Framework for Automated Robot Policy Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04974"
tags: ["ARPG", "MDP设计", "机器人策略"]
---

# LLMs as MDP Designers: A Dependency-Aware Agentic Framework for Automated Robot Policy Generation

让LLM充当MDP设计者，按依赖顺序建模并做局部验证，在Isaac Sim中提升环境可执行性与策略生成成功率。

[阅读原文](https://arxiv.org/abs/2611.04974)

## 内容

arXiv:2611.04974v1 Announce Type: cross
Abstract: We investigate the automated generation of executable robot reinforcement learning (RL) policies from natural-language task descriptions. Rather than using large language models (LLMs) as execution-time decision makers, we use them as designers that construct RL pipelines before deployment, including Markov decision process (MDP) formulation and simulator implementation. We identify a phase-wise structure in this problem: MDP formulation is dependency-structured and sequential, whereas simulator implementation becomes modular once the formulation is fixed. Based on this structure, we propose ARPG, a dependency-aware agentic framework that performs sequential MDP modeling, localized verification and correction, and simulator-structured implementation while externalizing intermediate artifacts. ARPG targets a key failure mode of automated policy generation: executable code may still yield non-learnable policies when state, action, reward, and termination artifacts are not semantically aligned. Experiments in Isaac Sim show that ARPG improves modeling correctness, environment executability, and policy-generation success compared with monolithic LLM baselines and off-the-shelf agentic systems. Additional demonstrations on custom robotics, standard RL, and engineering-domain MDPs further suggest that the same modeling pipeline can be reused beyond the main benchmark suite.
