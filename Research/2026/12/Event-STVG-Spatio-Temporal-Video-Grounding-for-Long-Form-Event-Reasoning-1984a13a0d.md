---
title: "Event-STVG: Spatio-Temporal Video Grounding for Long-Form Event Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.22444"
tags: ["Event-STVG", "时空视频定位", "MLLM评测"]
---

# Event-STVG: Spatio-Temporal Video Grounding for Long-Form Event Reasoning

提出事件级时空视频定位任务与4036条事件基准，最强MLLM仅5.14% m-vIoU。

[阅读原文](https://arxiv.org/abs/2610.22444)

## 内容

arXiv:2610.22444v2 Announce Type: replace
Abstract: Spatio-Temporal Video Grounding (STVG) aims to jointly localize a target in space and time given a natural-language query. Despite continued advances, existing STVG benchmarks remain largely centered on localizing targets through instance-specific descriptions, leaving them largely decoupled from long-form reasoning increasingly emphasized in multimodal large language models (MLLMs). In this paper, we introduce Event-STVG, a task that shifts STVG from locating what is described toward event-level reasoning by unifying long-form context, repeated-event disambiguation, event localization, role inference, and multi-target grounding. To facilitate research on Event-STVG, we construct a large-scale benchmark comprising 4,036 annotated event occurrences across eight domains. Experiments with state-of-the-art MLLMs reveal substantial difficulty, with the strongest model achieving only 5.14% m-vIoU at the 10-minute horizon. Across models, we observe declining target-hit rates in longer contexts, divergent temporal and spatial grounding capabilities, and persistent difficulties in semantic-role identification and complete multi-role grounding. Event-STVG establishes a new challenge for visual understanding in MLLMs, calling for future models that can jointly reason about complex events across space and time. Code and annotations are available at https://github.com/THU-KEG/EventSTVG
