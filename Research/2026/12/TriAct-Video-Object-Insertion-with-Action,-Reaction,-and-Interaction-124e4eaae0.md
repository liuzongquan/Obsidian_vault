---
title: "TriAct: Video Object Insertion with Action, Reaction, and Interaction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00393"
tags: ["TriAct", "视频物体插入", "交互生成"]
---

# TriAct: Video Object Insertion with Action, Reaction, and Interaction

提出响应式视频物体插入任务与TriAct框架，联合生成插入主体的动作与既有物体的反应，并建立TriAct-Bench。

[阅读原文](https://arxiv.org/abs/2612.00393)

## 内容

arXiv:2612.00393v1 Announce Type: new
Abstract: Inserting a new subject into an existing video often requires existing scene entities to respond to its actions. Reference-guided video insertion methods typically preserve the original behavior of these entities, limiting the interactions they can create. We introduce Responsive Video Object Insertion, the task of adding a reference subject to a video and generating a new interaction between that subject and existing scene entities. To tackle this challenge, we present TriAct, a framework guided by a reference image, per-entity bounding-box trajectories, and local captions. TriAct jointly generates the inserted subject's action and the reaction of existing entities to form the requested interaction, even when the source video contains no evidence of the event. We construct training pairs from real and synthetic interaction videos and selectively mask source regions that may retain cues from the original response. An optional vision-language pipeline translates a user's interaction request into motion and caption controls. For evaluation, we introduce TriAct-Bench, which evaluates two settings: restoring a recorded interaction by reinserting a removed participant and creating a new interaction in an existing video. On TriAct-Bench, TriAct improves reference appearance fidelity and trajectory adherence over the compared methods. It also achieves the highest VLM scores for interaction and reaction, and participants in a pairwise user study prefer TriAct over the baselines on both criteria.
