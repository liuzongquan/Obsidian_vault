---
title: "The Last Remote Sensing Model Built by Humans? Casting Any Earth Observation Task as Recursive Self-Improvement"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.18845"
tags: ["遥感", "编码智能体", "自改进"]
---

# The Last Remote Sensing Model Built by Humans? Casting Any Earth Observation Task as Recursive Self-Improvement

让通用编码智能体仅凭任务与验证器自动构建遥感模型，10项任务12小时内均超现有最优方法。

[阅读原文](https://arxiv.org/abs/2610.18845)

## 内容

arXiv:2610.18845v3 Announce Type: replace-cross
Abstract: Earth observation (EO) models are still built by hand. For each new task, experts design a training recipe and tune it against a benchmark. We show that this loop can be handed to an agent. Any verifiable task can be cast as a harness and a verifier, where the harness defines what the agent may use and the verifier defines what counts as success. Given only these two components, a general-purpose coding agent builds the EO model without human input and improves it recursively on its own outputs. The many sources of EO ground truth become verifiers, and settings long treated as separate research problems, from learning with a handful of labels to responding to a new disaster, become choices of the two components. On 10 EO tasks of five types, models that an agent builds within 12 hours surpass the state of the art on every one, against more than 1,000 published methods. The median lead is about half of all the progress that these methods have made over the classic baseline. With 0.2 to 4.3% of the training labels, agent-built models reach 72 to 108% of the state-of-the-art score obtained with all labels, and 10% of all labels, those of the verifier included, surpass the state of the art on land-cover mapping. On a single GPU, an agent surpasses it on eight of the 10 tasks, and stronger agents build stronger models. This establishes a new paradigm for EO, in which people design harnesses and verifiers and agents build the models, so EO models improve as agents do. Code and models are available at https://github.com/Yokoya-Lab-UTokyo/RSI4EO.
