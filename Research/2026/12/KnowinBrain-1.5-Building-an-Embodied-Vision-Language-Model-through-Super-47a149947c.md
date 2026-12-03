---
title: "KnowinBrain-1.5: Building an Embodied Vision-Language Model through Supervision and Capability Integration"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03702"
tags: ["KnowinBrain-1.5", "具身VLM", "Qwen3-VL"]
---

# KnowinBrain-1.5: Building an Embodied Vision-Language Model through Supervision and Capability Integration

基于Qwen3-VL-8B构建具身视觉语言模型KnowinBrain-1.5，在Embodied-Arena问答榜能力与基准两个视图均列第一。

[阅读原文](https://arxiv.org/abs/2612.03702)

## 内容

arXiv:2612.03702v1 Announce Type: new
Abstract: Embodied vision-language tasks require scene question answering, visual reasoning, and spatial grounding. We present KnowinBrain-1.5, built on Qwen3-VL-8B-Instruct, along with its training and evaluation recipe. We first train a shared foundation on approximately 1.05 million examples of multisource embodied supervision and then train a reasoning expert on 10,000 multiple-choice examples spanning eight capability groups. We initialize the student from this expert and use the original backbone and a scene question-answering expert to supervise mixed embodied prompts and scene prompts, respectively. Distillation matches hidden representations on student-generated responses, with equal base weights for the two domains. KnowinBrain-1.5 ranks first by average score in both views of the official Embodied-Arena Question Answering leaderboard, with 60.89 in the capability view and 66.42 in the benchmark view. Our studies of data composition, parameter merging, and teacher distillation show that increasing replay does not always improve scores, merging methods change performance across tasks, and continued distillation can improve individual tasks while lowering the overall average. These results reveal trade-offs between specialization and capability retention across tasks. We provide the training recipe and task-level evaluations and plan to release the model weights.
