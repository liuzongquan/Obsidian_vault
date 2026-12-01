---
title: "The GUI Is Not the State: Benchmarking Hidden-State Dependence in GUI World Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.32679"
tags: ["StateAliasBench", "GUI世界模型", "隐藏状态"]
---

# The GUI Is Not the State: Benchmarking Hidden-State Dependence in GUI World Models

提出StateAliasBench诊断GUI世界模型的状态别名问题，指出仅凭可观测界面无法推断决定后续转变的隐藏状态。

[阅读原文](https://arxiv.org/abs/2609.32679)

## 内容

arXiv:2609.32679v2 Announce Type: replace-cross
Abstract: Mainstream GUI World Models (GUI-WMs) use the current observation and action for training and native prediction, although the interface can omit transition-relevant state. This creates state aliasing: identical visible conditions can require different outcomes. To diagnose this failure mode, we introduce StateAliasBench, a diagnostic benchmark that explicitly isolates such ambiguities via strict pairing. Validated in real Android applications, it measures state-sensitive prediction and current-state recovery. History and task-oriented agent memory partially alleviate aliasing, yet retained operation evidence can still yield incorrect object states. A state-supervised reference pipeline validates the feasibility of state-conditioned prediction with frozen GUI-WMs, with robustness under application and history shifts, preserved fidelity, modest overhead, and downstream benefits. These findings motivate revisiting observation-conditioned training and native inference to account not only for what is visible, but also for the hidden transition state that determines what happens next.
