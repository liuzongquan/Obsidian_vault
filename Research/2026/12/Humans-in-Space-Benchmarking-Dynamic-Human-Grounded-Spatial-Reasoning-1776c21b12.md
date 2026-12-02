---
title: "Humans in Space: Benchmarking Dynamic Human-Grounded Spatial Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00948"
tags: ["HiSpace", "空间推理", "多模态基准"]
---

# Humans in Space: Benchmarking Dynamic Human-Grounded Spatial Reasoning

提出HiSpace基准，用6000个问题评估动态人本位空间推理，发现33个模型中瓶颈在于从视频恢复人体状态而非推理。

[阅读原文](https://arxiv.org/abs/2612.00948)

## 内容

arXiv:2612.00948v1 Announce Type: new
Abstract: People continually reshape the spatial meaning of a scene: walking and turning change what lies ahead, carrying changes where objects are, and a glance can single out an object to be found later. Understanding real-world scenes therefore requires dynamic human-grounded spatial reasoning: tracking how such behavior reorganizes spatial relations over time and constrains future outcomes. We introduce HiSpace (Humans in Space), a benchmark of 6,000 questions over 23.3 hours of exocentric video from eleven datasets. Its 16 tasks span person-relative relations, object manipulation, paths, gaze, and future and counterfactual outcomes, with every answer computed from 3D human and scene annotations. Across 33 model configurations, the strongest scores 60.0 on a chance-normalized scale but only 26.4 when it must locate an object singled out by an earlier relation. Controlled diagnostics locate the bottleneck in recovering human states from video rather than in reasoning over them: given annotated states as a text trace instead of the video, open models score 65 to 74 without thinking, against at most 41 from video even with thinking. They recognize which way a person faces but not how the person turns, and asking for the same object displacement in the person's frame rather than the camera's consistently lowers accuracy. Supervising these states in fine-tuning outperforms answer-only training and strengthens reliance on the video. HiSpace makes dynamic human-grounded spatial reasoning a measurable target for multimodal large language models.
