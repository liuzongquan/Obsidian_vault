---
title: "Structured 3D Scene Representations Improve VLM Spatial Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38360"
tags: ["VSI-Bench", "空间推理", "3D场景表示"]
---

# Structured 3D Scene Representations Improve VLM Spatial Reasoning

用现成重建与分割构建物体中心3D表示输入VLM，四个空间基准显著提升且无需微调，并给出检测指标失灵的分析。

[阅读原文](https://arxiv.org/abs/2611.38360)

## 内容

arXiv:2611.38360v1 Announce Type: new
Abstract: Vision-language models (VLMs) still struggle to reason about space from video, misjudging distances, sizes and directions. Yet simply telling them where objects are can make a large difference. Given the video together with a text list of the objects in the scene and their ground-truth metric 3D boxes, Gemini 3.8 Flash answers correctly 94.8% of a sample of questions from the spatial benchmark VSI-Bench, compared with 68.6% from the video alone. This 26.2-point gain shows that the VLM can use 3D geometry to answer spatial questions much more accurately than it can infer that geometry from video. The challenge is to recover such a list from images. We therefore build an object-centric 3D representation with off-the-shelf reconstruction and segmentation models, once per scene and before any question is known. Given to the VLM alongside the original frames, it significantly improves accuracy on four spatial benchmarks, without fine-tuning any model. It also improves all five frontier VLMs we tested and provides larger gains than other 3D perception methods with the same VLM. In a controlled study, we introduce one type of error at a time into ground-truth lists to see which errors matter most to the VLM. Missing an object needed to answer a question costs the VLM two thirds of what the whole list adds. In contrast, adding unrelated objects barely affects its answers, although detection metrics count each of them as an error. Our results show that conventional detection metrics do not fully reflect what matters for VLM spatial reasoning. Covering every object a question may ask about matters more than avoiding unrelated detections.
