---
title: "APT: Feedback-Driven Agentic Post-Training for Text-to-Image Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18097"
tags: ["APT", "智能体后训练", "文生图"]
---

# APT: Feedback-Driven Agentic Post-Training for Text-to-Image Generation

提出全自动APT框架，用三个Agent构建评测集、诊断模型弱点并生成RL数据，自适应后训练文生图模型。

[阅读原文](https://arxiv.org/abs/2610.18097)

## 内容

arXiv:2610.18097v1 Announce Type: cross
Abstract: Post-training is crucial for improving text-to-image models, yet existing pipelines typically rely on manually curated training data and fixed training distributions. We introduce APT (Agentic Post-Training), a fully automated framework that adaptively post-trains a base model according to its evolving capability profile. APT coordinates three agents to construct evaluation sets from user requirements, diagnose model-specific strengths and failure modes, and generate reinforcement learning data with an adaptive prompt distribution that emphasizes underperforming capabilities. By repeatedly evaluating, diagnosing, and updating the generator, APT lets the current model's behavior shape its next training tasks, forming a feedback loop inspired by recursive self-improvement. For general-purpose settings without user-specified evaluation scenarios, we further develop an evaluation harness that enables broad and diverse evaluation set generation. Experiments across multiple base models, benchmarks, and generation architectures demonstrate that APT is model-agnostic, benchmark-agnostic, architecture-agnostic, and fully automated.
