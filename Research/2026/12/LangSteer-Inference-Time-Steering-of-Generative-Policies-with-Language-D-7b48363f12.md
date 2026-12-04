---
title: "LangSteer: Inference-Time Steering of Generative Policies with Language-Derived Value Maps"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04646"
tags: ["LangSteer", "机器人策略", "语言引导"]
---

# LangSteer: Inference-Time Steering of Generative Policies with Language-Derived Value Maps

提出推理时引导框架LangSteer，用VLM把指令转为3D价值图并注入去噪回路，在四类指令扰动下成功率仅降3.1点。

[阅读原文](https://arxiv.org/abs/2612.04646)

## 内容

arXiv:2612.04646v1 Announce Type: cross
Abstract: A robot helping a person in unstructured environments must adapt the same skill to many situations to align with the person's directed preference. Natural language is an intuitive interface for this kind of guidance, yet the dominant approach to language-conditioned manipulation fuses semantic interpretation with motion generation into a single learned model. Such a model must cover a combinatorial space of scene constraints and phrasings, and adapting to new situations or wordings typically requires retraining or fine-tuning the policy. Our key insight is that semantic task specification and low-level motion generation should be decoupled, so that resolving an instruction against the scene happens outside the policy and does not compromise action generation. We introduce LangSteer, an inference-time steering framework that uses a vision-language model to convert each instruction into a set of value maps over the 3D scene, and injects gradients of those maps into the policy's denoising loop. On CALVIN, across both $\pi\_{0.5}$ and 3DDA, LangSteer stays within at most 3.1 percentage points of its unperturbed success rate under four systematic instruction perturbations, while the language-conditioned baseline loses up to 50.4 points and falls as low as 16.3% on the hardest axis. Additional experiments demonstrate LangSteer's ability to satisfy scene-grounded spatial and rotational preferences in simulation and on real hardware. Code is available at https://github.com/MIT-CLEAR-Lab/LangSteer.
