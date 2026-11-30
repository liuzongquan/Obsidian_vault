---
title: "Long-horizon Compositional Manipulation via Meta-Network Dynamic Adaptation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37211"
tags: ["SPELL", "LoRA组合", "长程操作"]
---

# Long-horizon Compositional Manipulation via Meta-Network Dynamic Adaptation

提出SPELL技能级参数编码框架，元网络按指令与演示生成适配器并在执行中动态激活，支持未见任务组合。

[阅读原文](https://arxiv.org/abs/2611.37211)

## 内容

arXiv:2611.37211v1 Announce Type: cross
Abstract: Vision-language-action (VLA) policies have greatly expanded the range of robotic manipulation behaviors learned from large-scale imitation data. However, adapting them to new long-horizon tasks remains challenging, as a single policy must identify, sequence, and execute multiple skills within a novel task composition. We introduce SPELL, a Skill-level Parameter Encoding framework for Long-horizon Learning that addresses this problem by composing task-specific adaptations directly in weight space. SPELL starts from LoRA experts trained on individual skills and learns a meta-network that, given a language instruction and visual demonstration, generates the adapters required for the skills composing a new task. During execution, SPELL dynamically activates the appropriate skill adapter as the task progresses, enabling adaptation to unseen compositions without target-task action labels or test-time gradient updates. We evaluate SPELL on held-out task compositions in CALVIN and LIBERO-10, on state-dependent compositions in Isaac Sim, and on a real-world Franka Emika Panda setup. Across these settings, SPELL improves long-horizon execution over monolithic policies and non-compositional adapter generation, showing that skill-level weight-space composition provides an effective mechanism for reusing learned expertise in novel task sequences.
