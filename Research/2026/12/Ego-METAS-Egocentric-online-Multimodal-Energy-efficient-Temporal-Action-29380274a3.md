---
title: "Ego-METAS: Egocentric online Multimodal Energy-efficient Temporal Action Segmentation benchmark"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.02246"
tags: ["Ego-METAS", "多模态感知", "能耗基准"]
---

# Ego-METAS: Egocentric online Multimodal Energy-efficient Temporal Action Segmentation benchmark

发布首个以第一视角多模态、能耗约束的在线时序动作分割基准，含百小时视频与可迁移能耗模型，并比较三种架构与感知策略。

[阅读原文](https://arxiv.org/abs/2606.02246)

## 内容

arXiv:2606.02246v2 Announce Type: replace
Abstract: To operate in the physical world, embodied agents must perceive their environment in an "always-on" fashion, reading sensors whose energy costs differ by orders of magnitude and that may fail or arrive late. Yet most prior work assumes unlimited energy and reliable inputs. We introduce Ego-METAS, the first Egocentric online Multimodal Energy-efficient Temporal Action Segmentation benchmark: more than 100 hours of untrimmed egocentric video from Ego-Exo4D, CMU-MMAC, and CaptainCook4D with up to 5 synchronized modalities, released with splits, annotations, features, and an analytical energy model retargetable to different devices. We formulate an online temporal action segmentation task where predictions are made under a sensing schedule (which sensors are read, how often, and when) that must fit an energy budget. Across three representative architectures (a temporal convolutional network, a causal Transformer, and a recurrent network), we compare training regimes and sensing strategies. Efficiency comes from choosing which sensors to read and how often, rather than when: reading every sensor at 30FPS brings little or no gain with the same training recipe over low-rate schedules of complementary sensors, and periodic schedules selected once on validation data, match or outperform learned policies adapting schedules based on input within the same budget. Only a non-causal oracle gains from read timing, at low budgets. The backbone and its training also matter: a single recurrent model trained once on randomized schedules serves every budget and loses less accuracy when sensors are missing. Ego-METAS thus provides a common basis to measure which sensing decisions are worth learning, and develop systems which can adapt to the energy and sensors available at deployment.
