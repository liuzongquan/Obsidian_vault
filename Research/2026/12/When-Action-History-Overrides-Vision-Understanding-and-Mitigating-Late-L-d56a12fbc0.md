---
title: "When Action History Overrides Vision: Understanding and Mitigating Late-Layer Copying in Multimodal Game Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05412"
tags: ["VLA", "晚期层复制", "Minecraft"]
---

# When Action History Overrides Vision: Understanding and Mitigating Late-Layer Copying in Multimodal Game Agents

发现游戏VLA智能体的末期注意力头导致陈旧动作复制，用掩码反事实LoRA缓解，OpenHA-7B通关27个世界中21个。

[阅读原文](https://arxiv.org/abs/2612.05412)

## 内容

arXiv:2612.05412v1 Announce Type: cross
Abstract: Vision-language-action (VLA) agents in 3D games condition each step on recent video frames and their own past actions to sustain motion across occlusions. When the scene changes abruptly, however, those past actions can override current vision: in Minecraft, an agent can note that a target vanished and still emit repeated attack commands. Studying three open VLA backbones from 2B to 9B parameters, we find that late hidden states still linearly encode visual target direction, yet a small set of late Softmax attention heads drives stale-action repetition. On identical camera-turn clips in fine-tuned OpenHA-7B, swapping those heads' outputs from a conflicting history induced 19 of 20 wrong-way turns, while the reverse swap restored all 20 turns. To suppress stale copying without freezing other action channels, we train LoRA adapters on paired histories with counterfactual loss masked to the changing channel. Under matched budgets, transition accuracy improves across all three backbones, and OpenHA-7B solves 21 of 27 closed-loop Minecraft worlds versus 12 for authentic-history training. In ViZDoom, a Minecraft-trained GameScaling-2B adapter cuts empty-air firing from 51.1% to 4.6% without Doom fine-tuning.
