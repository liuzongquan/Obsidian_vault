---
title: "RoboReason: Boosting Robotics-Relevant VLM Reasoning Through Scalable Data Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33778"
tags: ["RoboReason", "时空排序", "VLM数据生成"]
---

# RoboReason: Boosting Robotics-Relevant VLM Reasoning Through Scalable Data Generation

用机器人相机图像构造时空排序任务评测VLM，并提出可扩展数据生成提升其推理能力。

[阅读原文](https://arxiv.org/abs/2610.33778)

## 内容

arXiv:2610.33778v1 Announce Type: cross
Abstract: Vision-Language Models (VLMs) have demonstrated impressive performance when integrated into robot manipulation pipelines, but real-world evaluation of VLM capabilities on downstream robotics tasks is both difficult and expensive to scale. We propose that spatial and temporal ordering tasks using images from stereo and wrist cameras attached to real-world robots are particularly well-suited for evaluating visual reasoning capabilities, as they assess skills directly applicable to robots. We evaluate VLM reasoning abilities on three questions: ordering shuffled frames conditioned on a language description of the task, ordering objects depthwise based on distance from the camera, and ordering objects from left-to-right in pixel coordinates. The complexity of these tasks can also be modulated by changing the size of the set to sort. Our experiments show that several state-of-the-art vision-language models struggle on ordering tasks. To fix this, we propose a scalable autonomous training data generation pipeline, and show that both supervised finetuning and reinforcement-learning on the generated data can significantly improve VLM reasoning performance both on spatiotemporal ordering tasks as well as downstream robotics and visual reasoning tasks.
