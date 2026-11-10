---
title: "Beyond Modality Preference: Controlling Multimodal Arbitration under Modality Conflict in MLLMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12883"
tags: ["MLLM", "模态冲突", "注意力头"]
---

# Beyond Modality Preference: Controlling Multimodal Arbitration under Modality Conflict in MLLMs

发现MLLM中少量仲裁注意力头决定模态偏好，提出免训练干预在推理时控制视觉与文本依赖。

[阅读原文](https://arxiv.org/abs/2611.12883)

## 内容

arXiv:2611.12883v1 Announce Type: new
Abstract: Multimodal large language models (MLLMs) integrate information across modalities, but become unreliable when those modalities disagree. Under conflicting inputs, MLLMs may favor modalities that are not the most reliable for the task, thus motivating inference-time control of modality arbitration. We identify a small set of attention heads, termed arbitration heads, that causally influence whether predictions follow visual or textual evidence. Building on this, we introduce a lightweight, training-free intervention that biases these heads toward a designated trusted modality at inference time. The identified heads are stable across calibration set sizes and generalize across settings, and steering them enables effective bidirectional control of modality reliance across diverse benchmarks. Our findings identify an effective control mechanism to align MLLM predictions with task-specified modality priorities. The code is available at https://github.com/zhaoyingpan/modality-arbitration.
