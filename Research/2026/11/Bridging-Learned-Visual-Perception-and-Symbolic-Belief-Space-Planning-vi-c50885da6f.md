---
title: "Bridging Learned Visual Perception and Symbolic Belief-Space Planning via Probabilistic Grounding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.16884"
tags: ["VLM接地", "信念空间规划", "概率规划"]
---

# Bridging Learned Visual Perception and Symbolic Belief-Space Planning via Probabilistic Grounding

提出VLM概率接地范式，将谓词不确定性转为信念空间规划，提高机器人任务鲁棒性。

[阅读原文](https://arxiv.org/abs/2609.16884)

## 内容

arXiv:2609.16884v2 Announce Type: replace
Abstract: In partially observable settings, agents must act without full knowledge of the world state and rely on uncertain state-estimation pipelines. Obtaining grounded and verifiable symbolic plans under such uncertainty remains a key challenge. Recent work has integrated Vision-Language Models (VLMs) to bridge perception and symbolic reasoning, following two main paradigms. The first, VLM-as-planner, maps images directly to action sequences, and the second, VLM-as-grounder, grounds observations into symbolic predicates used as the initial state by off-the-shelf planners. Both approaches ignore uncertainty in the planning process, compromising robustness. We introduce a third paradigm, VLM-as-probabilistic-grounder, a novel approach that captures the uncertainty of VLM predicate groundings as a probability distribution over symbolic states. This enables planning in belief space and producing robust plans under uncertainty. Experiments in simulated household robot settings show improved robustness and task success over deterministic grounding, underscoring how our approach leverages foundation models for reliable planning under uncertainty.
