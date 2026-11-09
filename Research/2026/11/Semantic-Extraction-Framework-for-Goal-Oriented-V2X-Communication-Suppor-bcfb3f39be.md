---
title: "Semantic Extraction Framework for Goal-Oriented V2X Communication Supporting Safe Intersection Passage"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 66
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09118"
tags: ["V2X", "语义通信", "路口通行"]
---

# Semantic Extraction Framework for Goal-Oriented V2X Communication Supporting Safe Intersection Passage

提出面向安全路口通行的路侧语义提取框架，输出精简语义包，处理延迟低于15fps帧间隔。

[阅读原文](https://arxiv.org/abs/2611.09118)

## 内容

arXiv:2611.09118v1 Announce Type: cross
Abstract: This paper proposes a transmitter-side semantic extraction framework for goal-oriented Vehicle-to-Everything (V2X) communication supporting safe intersection passage. Instead of transmitting raw sensory data, roadside infrastructure extracts task-relevant semantic information from video and traffic-signal sequences and organizes them into compact semantic packets for low-latency driving-decision assistance. The intersection-passing problem is formulated as a set of traffic tasks under Japanese traffic regulations, and the proposed pipeline generates perception and intent semantics through object detection, object tracking, region-of-interest (ROI)-based semantic extraction, and recommended-action generation. The framework is implemented and evaluated on a self-constructed, CARLA-based single-vehicle dataset collected under clear weather conditions. Experimental results show high recommended-action accuracy within the tested task set, while the mean processing latency remains below the frame interval of the 15~fps input video.
