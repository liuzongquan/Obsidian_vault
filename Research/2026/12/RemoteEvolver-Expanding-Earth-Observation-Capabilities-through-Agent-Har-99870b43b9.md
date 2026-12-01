---
title: "RemoteEvolver: Expanding Earth Observation Capabilities through Agent Harness Evolution"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27110"
tags: ["RemoteEvolver", "Agent Harness", "遥感智能体"]
---

# RemoteEvolver: Expanding Earth Observation Capabilities through Agent Harness Evolution

外部harness借执行反馈演化工具与技能，两基准较初始状态提升8.18和23.86个点。

[阅读原文](https://arxiv.org/abs/2611.27110)

## 内容

arXiv:2611.27110v2 Announce Type: replace
Abstract: We are interested in developing a continually self-improving remote sensing agentic system. It should identify and address its capability gaps, retaining the resulting improvements to enhance performance on subsequent tasks. However, existing systems typically rely on fixed toolsets and confine their experience accumulation to re-orchestrating predefined capabilities, constraining both capability expansion and the transfer of improvements across tasks. As the infrastructure for agentic systems, the harness manages tools and workflow knowledge as editable, persistent resources outside the base model. These resources can therefore be updated and reused across tasks without additional post-training. Based on these observations, we propose RemoteEvolver, an external harness for remote sensing agents that drives tool and workflow evolution through execution feedback. With the base model parameters fixed, RemoteEvolver acquires missing specialized tools on demand and distills verified successful execution experience from individual tasks into agent skills that can be reused across tasks. The acquired tools and accumulated skills jointly support planning and execution on subsequent tasks. Experiments on Earth-Bench and OpenEarthAgent-Bench show that RemoteEvolver achieves average accuracy gains of 8.18 and 23.86 percentage points over its initial state when tools are fully available and partially missing. Under the same settings, it also outperforms the state-of-the-art methods by an average of 6.77 and 17.10 percentage points, respectively. The code is publicly available at https://github.com/XuShengXianggg/RemoteEvolver.
