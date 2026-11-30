---
title: "Social Interaction Video Generation Needs a Social Plan"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37376"
tags: ["InterVideo", "社交视频生成", "VLM规划"]
---

# Social Interaction Video Generation Needs a Social Plan

InterVideo先用VLM生成含3D动作、注视与情绪的社交计划再生成视频，双人交互VQA准确率0.709高于基线0.644。

[阅读原文](https://arxiv.org/abs/2611.37376)

## 内容

arXiv:2611.37376v1 Announce Type: cross
Abstract: We address text-driven social interaction video generation, where a caption names only the action and social norms decide the rest, such as who responds and when, where each person looks, and how each person feels. Although video generation has advanced significantly in the past few years, existing models still often get these interactions wrong, adding or dropping people, leaving actions unanswered, and performing actions out of order. We present InterVideo, which represents social behavior as a social plan of every person's 3D motion, gaze, and emotion. A vision-language model (VLM) trained on motion capture and in-the-wild videos generates the plan's motion and gaze from the caption, a learned critic chooses among its samples, and a larger VLM infers emotion. A video diffusion model then generates the video from the plan, following each person's pose, gaze, and emotion. On 400 held-out two-person captions, InterVideo depicts the interactions more faithfully than the video model it is built on (VQA accuracy .709 vs. .644) at comparable visual quality, with the largest gains in the people's actions, interactions, and gaze.
