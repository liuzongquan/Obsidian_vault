---
title: "Rule2Referee: An Efficient Referee Framework for Functional Fitness via Rulebook and Video Alignment"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04917"
tags: ["Rule2Referee", "健身裁判", "规则对齐"]
---

# Rule2Referee: An Efficient Referee Framework for Functional Fitness via Rulebook and Video Alignment

Rule2Referee用LLM从规则手册编译动作时序模式与视频对齐，RepCountA计数nMAE降22.7%、token用量少3.7倍。

[阅读原文](https://arxiv.org/abs/2612.04917)

## 内容

arXiv:2612.04917v1 Announce Type: new
Abstract: In functional fitness, rulebooks define movement boundaries and validity requirements, providing consistent standards for repetition (rep) segmentation and assessment. Existing segmentation methods rely on learned periodic patterns or manually defined procedures that may not align with rulebooks. General Vision-Language Models (VLMs) struggle to capture fine-grained movement and link rules to visual evidence, while existing coaching frameworks often rely on human-defined features or evaluation procedures, risking rule-inconsistent assessments. Moreover, processing numerous video frames incurs high token and computational overhead. To this end, we propose Rule2Referee, an efficient referee framework aligning rulebooks with videos for automated rep segmentation and consistent assessment. A constrained Large Language Model (LLM)-based compilation derives a movement-specific Temporal Phase Pattern (TPP) from rulebooks. A general matching method aligns TPP with kinematic trends to locate rep boundaries and rule-aligned keyframes. Then, a compact, rule-linked evidence enables efficient LLM assessment. Experiments across multiple datasets show a 22.7% relative reduction in rep counting nMAE on RepCountA and an improvement of 6.2 points in valid rep assessment F1 on CFRep over the best baselines. Rule2Referee uses 3.7x fewer input tokens than video-based VLMs with higher accuracy. A collaborative edge deployment on Jetson Xavier and GPU workstation demonstrates Rule2Referee's practical feasibility.
