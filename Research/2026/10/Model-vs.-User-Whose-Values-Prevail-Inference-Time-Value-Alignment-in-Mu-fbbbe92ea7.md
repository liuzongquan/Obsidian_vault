---
title: "Model vs. User: Whose Values Prevail? Inference-Time Value Alignment in Multi-Turn Conversations"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 73
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19817"
tags: ["推理时对齐", "多轮对话", "价值权衡"]
---

# Model vs. User: Whose Values Prevail? Inference-Time Value Alignment in Multi-Turn Conversations

评估四种提示与激活引导方法在多轮对话中的价值对齐效果，发现当助手与用户价值方向相反时，符合助手基线偏置的一方常占优，早期有效果常随轮次衰减或反转。

[阅读原文](https://arxiv.org/abs/2610.19817)

## 内容

arXiv:2610.19817v1 Announce Type: new
Abstract: Human values shape how we expect language models to behave. Dominant alignment approaches treat values as global objectives, although the appropriate value orientation is personal and contextual. Training-free alignment can steer models toward target values at inference time, yet has been largely evaluated in single-turn settings and with a single steering direction (e.g., toward safety). We evaluate four prompt- and activation-based steering methods in multi-turn conversations, where user and assistant models push toward the same or opposing, equally desirable values. We track alignment with a linear probe across three models and two value trade-offs. When assistant and user pull in opposite directions, the side matching the assistant's baseline bias often prevails, and effects that look successful early often fade or reverse after a few turns. Steering should therefore be evaluated over full conversations and in both directions of a value trade-off.
