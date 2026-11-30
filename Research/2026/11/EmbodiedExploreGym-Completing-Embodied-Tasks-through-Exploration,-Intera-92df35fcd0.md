---
title: "EmbodiedExploreGym: Completing Embodied Tasks through Exploration, Interaction, and Memory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36464"
tags: ["EmbodiedExploreGym", "具身任务", "Gemini-4-Argon"]
---

# EmbodiedExploreGym: Completing Embodied Tasks through Exploration, Interaction, and Memory

论文基于UnrealZoo推出具身探索交互环境与307任务基准，12个MLLM中Gemini-4-Argon完成率最高为67.43%，长期记忆是区分能力的关键。

[阅读原文](https://arxiv.org/abs/2611.36464)

## 内容

arXiv:2611.36464v1 Announce Type: new
Abstract: Multimodal large language models (MLLMs) increasingly serve as embodied brains that plan tasks and invoke tools over extended interactions. Evaluating this role calls for diverse tasks that connect exploration, information acquisition, and subsequent decisions through a common execution interface. We introduce EmbodiedExploreGym, a configurable 3D interactive environment built on UnrealZoo for constructing and evaluating embodied tasks. The Gym provides first-person observations and a unified tool interface that handles spatial computation and path execution, so evaluation can focus on task planning. Within this environment, we construct EmbodiedExploreBench, comprising 307 validated tasks covering 12 task types in 11 indoor and outdoor scenes. Evaluation of 12 MLLMs on this benchmark measures sustained task execution, with the strongest model, Gemini-4-Argon, completing 67.43% of tasks. Long-term memory distinguishes model performance, and the rankings by subtask completion and overall task success reveal the importance of coordinating execution across task stages. These findings identify priorities for developing embodied agents powered by MLLMs that can reliably plan and complete these tasks.
