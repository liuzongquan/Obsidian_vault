---
title: "RescueVLM: Model-Agnostic Vision-Language Framework for Rescue Drone Imagery"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18813"
tags: ["RescueVLM", "救援无人机", "免训练"]
---

# RescueVLM: Model-Agnostic Vision-Language Framework for Rescue Drone Imagery

开源免训练救援无人机影像分诊工具RescueVLM，本地运行可切换模型，单条自然语言查询返回带标注的候选帧。

[阅读原文](https://arxiv.org/abs/2611.18813)

## 内容

arXiv:2611.18813v1 Announce Type: new
Abstract: A single unmanned aerial vehicle (UAV) mission over an incident site produces hundreds of images, far more than a rescue commander can review under time pressure, and human screening of destruction imagery carries a documented psychological cost. The two obvious remedies both fail in search and rescue (SAR) practice: cloud vision-language model (VLM) services are excluded because the imagery must not leave the incident network under GDPR and German civil-protection (BOS) rules, and fine-tuned specialist detectors age quickly while retraining and re-certifying them exceeds most SAR organizations resources. We present RescueVLM, an open-source, training-free and model-agnostic triage tool built on SketchVLM: a general-purpose open-weight VLM runs fully on-premise and is swapped for a newer model through a simple dropdown selection, so triage quality grows with the underlying models because all task knowledge lives in prompts and an output contract rather than in trained weights. One natural-language query over a mission folder returns a ranked shortlist with per-image justifications, editable SVG overlay annotations, and a GPS map of the hits. In a qualitative evaluation on German fire-brigade field data from three real deployments and a live fire exercise, a single query condenses an entire survey mission into a handful of annotated frames that a commander can review at a glance.
