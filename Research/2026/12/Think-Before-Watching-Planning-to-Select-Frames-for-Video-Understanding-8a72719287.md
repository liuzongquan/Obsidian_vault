---
title: "Think Before Watching: Planning to Select Frames for Video Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39331"
tags: ["TBW", "帧选择", "视频理解"]
---

# Think Before Watching: Planning to Select Frames for Video Understanding

提出免训练TBW用LLM规划下一时间区域、VLM执行证据评估，使Qwen3-VL-32B在LVBench绝对提升11.5点。

[阅读原文](https://arxiv.org/abs/2611.39331)

## 内容

arXiv:2611.39331v1 Announce Type: new
Abstract: Video understanding requires models to capture complex spatial and temporal dependencies across long sequences; yet, processing every frame is computationally expensive and often redundant. We present Think Before Watching (TBW), a training-free, planning-guided frame-selection framework that enhances video understanding without modifying the underlying model. Before feeding frames into a vision-language model, an LLM planner sequentially decides which temporal region to inspect next and when to stop. A VLM executor evaluates each proposed region for question-relevant evidence. By thinking before watching the video, our method avoids wasting computation on uninformative segments and focuses processing on useful evidence. TBW is plug-and-play in existing video models without any additional training. Extensive experiments demonstrate that our approach improves accuracy across diverse video-understanding tasks, including long- and short-term reasoning, egocentric and exocentric settings, and both spatial and temporal question types, with the largest gains where the evidence is sparse and must be located. Most notably, Qwen3-VL-32B equipped with TBW achieves an absolute gain of 11.5 points (27.8% relative) on LVBench. At a 0.5-point accuracy drop, the full TBW pipeline reduces effectively processed frames by 23x and doubles throughput relative to dense fixed-FPS sampling. Grid-based frame packing lowers the cost of each observation, while planning reduces the number of observations required.
