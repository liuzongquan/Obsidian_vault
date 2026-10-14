---
title: "Beyond Reward Engineering: A Data Recipe for Long-Context Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.18831"
tags: ["长上下文RL", "数据配方", "GRPO"]
---

# Beyond Reward Engineering: A Data Recipe for Long-Context Reinforcement Learning

提出以数据为中心的长上下文RL配方，三类任务约14K样本，在七个基准平均提升3.2-7.2分并迁移到智能体任务。

[阅读原文](https://arxiv.org/abs/2606.18831)

## 内容

arXiv:2606.18831v2 Announce Type: replace-cross
Abstract: Long-context reasoning is an essential capability for large language models, particularly when they are deployed as autonomous agents that must reason over lengthy trajectories. Reinforcement learning (RL) has recently emerged as a dominant paradigm for improving this ability, yet existing work largely focuses on reward engineering while diverse training data remains scarce. We revisit this problem from a data-centric perspective and show that a simple yet effective data recipe alone, paired with a minimal outcome-based GRPO setup, suffices to substantially improve long-context reasoning. Our recipe targets three complementary task families -- retrieval, multi-evidence synthesis, and reasoning -- for which we construct and curate eight datasets totaling ~14K examples. Experiments on three models (Qwen3-4B/8B/30B-A3B) yield average gains of +7.2/+3.2/+6.4 points across seven long-context benchmarks, surpassing prior RL training sets. We further demonstrate that these gains transfer to agentic tasks, where continuing RL training on an agent-tuned model with our data recipe improves GAIA by +4.8 and BrowseComp by +7.0 points. We will release our datasets to facilitate future research.
