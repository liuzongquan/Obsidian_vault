---
title: "123D: Unifying Multi-Modal Autonomous Driving Data at Scale"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.08084"
tags: ["123D", "自动驾驶数据", "多模态统一"]
---

# 123D: Unifying Multi-Modal Autonomous Driving Data at Scale

开源123D框架统一8个自动驾驶数据集约3400小时数据，混合训练泛化更好。

[阅读原文](https://arxiv.org/abs/2605.08084)

## 内容

arXiv:2605.08084v2 Announce Type: replace-cross
Abstract: The pursuit of autonomous driving has produced one of the richest sensor data collections in all of robotics. However, public datasets are fragmented, as each release adopts different modalities, such as cameras, lidar, ego states, annotations, and HD maps, recorded at different rates and with incompatible conventions. Consolidating diverse open data sources has enabled generalist models in computer vision, language, and robotics. In driving, such consolidation has so far been limited in scope to support specific sub-areas like perception, planning, or simulation. We present 123D, an open-source framework that unifies multi-modal driving data in a shared format, storing each modality at its native rate, and supporting multiple tasks via a common API and an interactive 3D viewer. We consolidate eight real-world datasets spanning about 3,400 hours and 97,000 kilometers with diverse sensor rigs and domains, and provide a CARLA simulator pipeline that can collect synthetic data at scale, demonstrated with our L3AD dataset. Across 3D object detection, reinforcement learning for planning, and end-to-end driving, we find that models trained on dataset mixtures generalize best, even at the same training budget. Code and documentation are available at https://github.com/kesai-labs/py123d.
