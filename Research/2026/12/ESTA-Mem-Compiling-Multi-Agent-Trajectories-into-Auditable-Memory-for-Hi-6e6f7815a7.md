---
title: "ESTA-Mem: Compiling Multi-Agent Trajectories into Auditable Memory for High-Resolution Visual Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05939"
tags: ["ESTA-Mem", "多智能体记忆", "高分辨率VQA"]
---

# ESTA-Mem: Compiling Multi-Agent Trajectories into Auditable Memory for High-Resolution Visual Reasoning

提出事件溯源可审计记忆系统ESTA-Mem，将交互历史绑定观测与验证记录，V*与TreeBench分别提升2.6与4.2个百分点。

[阅读原文](https://arxiv.org/abs/2612.05939)

## 内容

arXiv:2612.05939v1 Announce Type: new
Abstract: Cognitive science shows that human visual memory binds observations to their sources for reliable decisions. In recent years, multimodal large language models (MLLMs) have approached human visual reasoning ability, but processing high-resolution images remains challenging. Existing agent methods enhance the visual perception ability of MLLMs, and multi-agent systems further improve complex reasoning by splitting tasks and assigning them to specialized roles. However, as multi-agent interactions increase, the shared history grows longer without clear links between visual findings and reasoning conclusions. Inspired by cognitive science, we propose ESTA-Mem, an Event-Sourced, Typed, and Auditable Memory system that integrates interaction history into an evolving task state. Linked structures explicitly bind candidate answers to corresponding observations and verification records, while a memory agent proposes updates. Each agent receives these relations through a view tailored to its role, avoiding repeated reconstruction from mixed histories. This clarifies the current task state and next steps for each agent, making memory an active driver of multi-agent visual reasoning. We test our method on five high-resolution benchmarks. ESTA-Mem improves the baseline by 2.6 and 4.2 percentage points on V$^\star$ and TreeBench, respectively, and outperforms the compared memory methods. Results show that memory organization itself matters, improving visual reasoning without stronger models or longer reasoning.
