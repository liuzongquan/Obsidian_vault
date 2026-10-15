---
title: "Retell, Reward, Repeat: Reinforcement Learning for Narrative Theory-Informed Story Retelling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2601.17226"
tags: ["反事实叙事", "叙事理论", "RL后训练"]
---

# Retell, Reward, Repeat: Reinforcement Learning for Narrative Theory-Informed Story Retelling

提出叙事理论驱动的RL流程RRR，训练7/8B模型生成因果结构更合理的反事实故事。

[阅读原文](https://arxiv.org/abs/2601.17226)

## 内容

arXiv:2601.17226v3 Announce Type: replace-cross
Abstract: Counterfactual storytelling exposes LLM shortcomings in causal reasoning, where few-shot prompting and SFT fail to produce logical and rational narratives. This case study introduces Retell, Reward, Repeat (RRR), a narrative theory-informed RL pipeline that teaches causal story structure. We extend an existing counterfactual stories dataset with human-annotated stages of narrative equilibrium, synthesising Structuralist Narratology with scalar narrativity. An aligned LLM-as-judge automates this framework to output reward signals, teaching the policy LLM to generate texts with causal narrative structure. Evaluations show that RRR-trained 7/8B LLMs outperform few-shot and SFT baselines in logic, rationality, and completeness, also aligning with a blind human preference subset. RRR offers a linguistically grounded, cost-effective post-training mechanism for LLM storytelling using a small, query-only dataset, showing the value of integrating linguistic theories into contemporary NLP.
