---
title: "Writer-R1: Dynamic Rubric Mining for Reinforcement Learning of Open-Ended Writing"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 85
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.15061"
tags: ["Writer-R1", "Rubric生成", "开放写作"]
---

# Writer-R1: Dynamic Rubric Mining for Reinforcement Learning of Open-Ended Writing

提出Writer-R1，用归纳式Rubric生成和强化学习训练开放写作，WritingBench提升0.182。

[阅读原文](https://arxiv.org/abs/2603.15061)

## 内容

arXiv:2603.15061v2 Announce Type: replace
Abstract: Training models for open-ended writing requires diverse prompts and sufficiently precise specifications of response quality. Constructing such specifications at scale entails recovering task requirements, consolidating overlapping criteria, and defining observable differences between performance levels. We introduce Writer-R1, a writing training pipeline built around Inductive Rubric Generation (IRG), which integrates these operations into an automated rubric construction procedure. The pipeline expands an open writing corpus and uses the resulting prompt-specific rubrics throughout supervised training and reinforcement learning (RL). Each rubric is concatenated with the user request and also defines the reward criteria, making the requirements used for assessment available to the writer before generation. A compact model, RubricGen-4B, learns to supply rubrics for new requests. Writer-R1 improves WritingBench scores by 0.182 and 0.158 over the 4B and 8B backbones, respectively, with gains also on HelloBench. Training ablations favor IRG over direct rubric generation, and further analyses support rubric transfer and the robustness of writer improvements across evaluators. These results support using inductively mined rubrics as both generation guidance and reward specifications for open-ended writing.
