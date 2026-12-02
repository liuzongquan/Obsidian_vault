---
title: "FaB-Fly: Foresight and Backtracking for Aerial Vision-and-Language Navigation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01211"
tags: ["FaB-Fly", "空中导航", "VLN"]
---

# FaB-Fly: Foresight and Backtracking for Aerial Vision-and-Language Navigation

提出零样本层次化空中视觉语言导航框架FaB-Fly，用视频世界模型前瞻候选目标并以回溯纠错，在AerialVLN上成功率优于基线。

[阅读原文](https://arxiv.org/abs/2612.01211)

## 内容

arXiv:2612.01211v1 Announce Type: new
Abstract: In aerial vision-and-language navigation, an unmanned aerial vehicle (UAV) follows natural-language instructions specifying landmarks and movement relative to them. Recent memory-based hierarchical approaches retrieve candidate landmark locations from memory and use a planner to select successive targets. However, several locations may match the same landmark description, so the planner must assess whether flying to each candidate would satisfy the instruction. If the UAV moves on after arrival without checking whether its flight followed the instruction, an incorrect choice can lead to further navigation errors. We propose FaB-Fly, a zero-shot hierarchical navigation framework that uses Foresight to select targets and Backtracking to recover from incorrect target choices. Foresight uses a video world model to generate a flight video for each candidate, based on the current observation and a candidate-specific movement instruction. A multimodal large language model compares the predicted videos against the corresponding part of the navigation instruction to select the target. After execution, Backtracking evaluates the observed flight against the same part of the instruction. If the observed flight does not match that part, the UAV returns to the previous decision point and retries with another candidate. Experiments on AerialVLN-S and AerialVLN-Fine show that FaB-Fly outperforms baseline methods in success rate. Further analyses confirm the effectiveness of both Foresight and Backtracking, and show a favorable trade-off between performance and computation time.
