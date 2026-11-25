---
title: "Video Models are Excellent Motion Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32432"
tags: ["视频基础模型", "动作生成", "3D骨架评测"]
---

# Video Models are Excellent Motion Models

提出统一评测框架比较视频与专用动作模型，发现视频基础模型生成的动作更自然、覆盖更广。

[阅读原文](https://arxiv.org/abs/2611.32432)

## 内容

arXiv:2611.32432v1 Announce Type: new
Abstract: Video foundation models have emerged as powerful generators of dynamic visual content, exhibiting remarkable capabilities in synthesizing complex actions and interactions. We argue that these models have also become excellent motion generators, with motion priors that are richer and more general than those learned by dedicated motion models. Their advantage extends beyond visual realism and is manifested in two important aspects: motion naturalness, including coherent body coordination, physical plausibility, and realistic interactions with objects and the environment; and motion scope, encompassing a much broader range of activities and semantic coherence, particularly uncommon, complex, and compound actions. To investigate this position, we introduce a common evaluation framework that compares video and dedicated motion models through three complementary settings: text-only motion generation, reconstruction of video-generated motion from sparse keyframes, and video-based enrichment of motion-model outputs. By converting all outputs into a shared 3D skeletal representation, we evaluate motion naturalness, semantic alignment, action coverage, physical motion characteristics, and fidelity to motion constraints. Our results suggest that video foundation models can generate more natural and semantically meaningful movements, particularly for complex and compound actions. Moreover, we investigate motion-conditioned generation through loose skeletal control, finding that dedicated motion models do not consistently improve video-generated motion, while video models can enrich skeletal animations using sparse motion guidance. Our findings suggest a shift in the role of specialized motion models, from generating complete animations to guiding and controlling the richer motion capabilities already embedded in video foundation models.
