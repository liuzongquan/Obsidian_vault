---
title: "Experiment-as-Code Labs: A Declarative Stack for AI-Driven Scientific Discovery"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.04375"
tags: ["EaC Labs", "自主实验室", "科学发现"]
---

# Experiment-as-Code Labs: A Declarative Stack for AI-Driven Scientific Discovery

提出Experiment-as-Code实验室范式，将实验写成声明式配置并编译到仪器API供AI智能体执行。

[阅读原文](https://arxiv.org/abs/2605.04375)

## 内容

arXiv:2605.04375v3 Announce Type: replace-cross
Abstract: To unleash the full potential of AI for Science, we must untether the agents from a purely digital environment. The agent's ability to control and explore in real-world labs is essential because the physical lab remains foundational to scientific discovery. While some tasks can be performed on a computer (e.g., data analysis, running simulated experiments), Eureka moments could occur at any time while operating lab instruments (e.g., when a scientist notices unexpected clues, intuition may prompt a real-time course change). Although autonomous labs are on the rise, which expose programmable APIs to control scientific instruments via software, bridging the gap between increasingly powerful AI agents and automated lab equipment requires innovation that draws insights from computer systems.
We propose a new paradigm called ``Experiment-as-Code (EaC) Labs,'' where a core concept is to encode experiments as declarative configurations that can be compiled down to device-level APIs. AI agents come up with hypotheses and experiments, written as an ensemble of declarative configurations. The systems layer performs program analysis, safety checks, resource assignment, and job orchestration. Finally, programmatic experimentation occurs via actuating the device APIs. This is a general stack that is science-, lab-, and instrument-independent, representing a novel synthesis across the physical, systems, and intelligence layers to unleash the next breakthrough in AI for Science.
