---
title: "Aria-Structure: Methods for Structural Reasoning in Music"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00553"
tags: ["Aria-Structure", "音乐生成", "多轮交互"]
---

# Aria-Structure: Methods for Structural Reasoning in Music

提出Aria-Structure多轮音乐交互系统，微调转接模型胜率75%。

[阅读原文](https://arxiv.org/abs/2612.00553)

## 内容

arXiv:2612.00553v1 Announce Type: cross
Abstract: We introduce Aria-Structure, a multi-turn musical system that allows users to interact with music models in a chat-like format: users supply a prompt (on a piano), the model generates completions, and then, the users can interrupt with secondary, follow-up themes. The system flexibly interweaves these into larger musical structures. As such, Aria-Structure enables both (1) co-creation of music structures as well as (2) structure-infilling from human musical ideas. Aria-Structure is built off of Aria, a state-of-the-art, autoregressive music model; Aria, however, was not trained to handle complex multi-turn interactions or interruptions. Motivated by recent post-training and inference-time techniques in language modeling, we compare three different mechanisms for building this system: (1) a context-surgery baseline, whereby the system deterministically completes the interruption for a set amount of time before switching back to continuing earlier prompts. (2) a linear interpolation approach, where the system uses an inference-time technique (called Classifier-Free Guidance) to flexibly transition between interjections based on planned schedules. (3) a model fine-tuned on a recipe of mined interruption data. We find through preference-pair evaluations that fine-tuned transition models are preferred (win-rate 75%, vs. 40% for the base model). Aria-Structure points toward more naturalistic interaction with creative systems. Going forward, we intend to support larger-scale structural reasoning -- moving from single-turn interactions to multi-turn sequences -- so that artists can experiment with, ideate on, and create more complex musical structures.
