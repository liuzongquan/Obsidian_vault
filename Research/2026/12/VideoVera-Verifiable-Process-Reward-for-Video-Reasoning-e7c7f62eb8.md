---
title: "VideoVera: Verifiable Process Reward for Video Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39100"
tags: ["VideoVera", "过程奖励", "视频推理"]
---

# VideoVera: Verifiable Process Reward for Video Reasoning

提出VideoVera用数据标注自动生成可验证视频推理轨迹，构建27k数据，训练模型在VideoVera-Bench上取得最高联合准确率。

[阅读原文](https://arxiv.org/abs/2611.39100)

## 内容

arXiv:2611.39100v1 Announce Type: new
Abstract: A correct final answer can conceal errors in a multimodal foundation model's intermediate reasoning, yet final-answer rewards provide no direct feedback on these errors. We introduce VideoVera, an annotation-driven pipeline that generates video question-answer pairs and verifiable reasoning traces from existing dataset annotations. Across eight spatial, temporal, and route reasoning tasks, task-specific rules convert action segments, 3D object locations, camera poses, and navigation trajectories into reference answers and ordered reasoning steps. These traces enable deterministic checking of model-generated steps and support both process evaluation and graded reinforcement learning rewards, without per-example manual or LLM-based trace annotation. Using this pipeline, we construct VideoVera-27k for GRPO fine-tuning of Qwen3-VL-8B-Instruct and VideoVera-Bench, a benchmark of 1,000 examples with sampled human quality checks. Our trained model achieves the highest MCQ accuracy (55.8%) and joint trace-and-answer accuracy (22.9%) among evaluated models on VideoVera-Bench, with transfer gains on selected external spatial and temporal reasoning tasks. We plan to release the model weights and source code.
