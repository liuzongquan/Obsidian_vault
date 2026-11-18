---
title: "VZCrash: A Large-Scale IMU Dataset of Ego-Vehicle Crashes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.06074"
tags: ["VZCrash", "IMU数据", "碰撞检测"]
---

# VZCrash: A Large-Scale IMU Dataset of Ego-Vehicle Crashes

论文发布VZCrash，含超3.1万次真实碰撞与15.8万负样本的IMU遥测数据集，并评测从阈值法到深度模型的碰撞检测。

[阅读原文](https://arxiv.org/abs/2606.06074)

## 内容

arXiv:2606.06074v2 Announce Type: replace
Abstract: We introduce VZCrash, the largest publicly available dataset of real-world vehicle collision data featuring Inertial Measurement Unit (IMU) telemetry. The dataset contains more than 31,000 validated crashes and 158,000 negative samples, including hard cases and distractors. Each sample includes acceleration and angular velocity at 100 Hz, and GPS speed at 1 Hz. Events in VZCrash were captured by devices installed on a fleet of 73,010 commercial vehicles of different sizes driving in the United States over the span of several years. We also present an extensive experimental study enabled by the volume of the dataset. We first benchmark several different approaches, from a simple threshold-based heuristic to state-of-the-art deep learning models. Then, we present an experiment demonstrating the importance of scaling data to train high-quality crash detection models, and we show that scale is especially important when these models need to be deployed into a real-world environment.
