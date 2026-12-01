---
title: "WALDO: One-Shot Exemplar-Conditioned Object Detection in Cluttered Scenes with World-Model Features"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.28216"
tags: ["WALDO", "单样本检测", "世界模型"]
---

# WALDO: One-Shot Exemplar-Conditioned Object Detection in Cluttered Scenes with World-Model Features

提出单样本实例检测器WALDO，在冻结自监督特征上加小型检测头，并比较DINOv3与V-JEPA 2.1特征。

[阅读原文](https://arxiv.org/abs/2608.28216)

## 内容

arXiv:2608.28216v3 Announce Type: replace
Abstract: Large vision-language models usually prioritize finding a particular object instance in a cluttered scene from a single reference image and indicating when it is not present. We ask whether the representations of a world model add something that the strongest self-supervised image features do not have. We introduce WALDO, a one-shot detector that finds a specific object instance in a cluttered real scene from a single reference image. In general, instance detection requires per-object training. Given one photo of an object, we want to find that exact object in a cluttered scene, or say it is not there. Open-vocabulary detectors and vision-language models find objects by category, so they cannot tell one mug from another that looks alike. We show that a small head on frozen self-supervised features can do this task. It localizes objects it has never seen, with no training per object. We then compare an image model, DINOv3, with a video world model, V-JEPA 2.1. They succeed on different queries. But V-JEPA helps only when a still image goes through its image pathway, not when the image is fed as a short video. Joining the two at the output gives a modest gain in localization. It does not hurt the model's ability to tell whether the object is there at all. Vision-language models and image-guided detectors rarely find the specific instance, and they are much slower.
