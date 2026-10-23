---
title: "Survival is the Only Reward: Sustainable Self-Training Through Environment-Mediated Selection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2601.12310"
tags: ["自训练", "环境选择", "负空间学习"]
---

# Survival is the Only Reward: Sustainable Self-Training Through Environment-Mediated Selection

提出仅以环境存续为选择信号的自训练架构，主张可规避奖励破解与语义漂移，并观察到模型自发形成试探性失败等元学习策略。

[阅读原文](https://arxiv.org/abs/2601.12310)

## 内容

arXiv:2601.12310v3 Announce Type: replace
Abstract: Self-training systems often degenerate due to the lack of an external criterion for judging data quality, leading to reward hacking and semantic drift. This paper provides a proof-of-concept system architecture for stable self-training under sparse external feedback and bounded memory, and empirically characterises its learning dynamics and failure modes.
We introduce a self-training architecture in which learning is mediated exclusively by environmental viability, rather than by reward, objective functions, or externally defined fitness criteria. Candidate behaviours are executed under real resource constraints, and only those whose environmental effects both persist and preserve the possibility of future interaction are propagated. The environment does not provide semantic feedback, dense rewards, or task-specific supervision; selection operates solely through differential survival of behaviours as world-altering events, making proxy optimisation impossible and rendering reward-hacking evolutionarily unstable.
Analysis of semantic dynamics shows that improvement arises primarily through the persistence of effective and repeatable strategies under a regime of consolidation and pruning, a paradigm we refer to as negative-space learning (NSL), and that models develop meta-learning strategies (such as deliberate experimental failure in order to elicit informative error messages) without explicit instruction. This work establishes that environment-grounded selection enables sustainable open-ended self-improvement, offering a viable path toward more robust and generalisable autonomous systems without reliance on human-curated data or complex reward shaping.
