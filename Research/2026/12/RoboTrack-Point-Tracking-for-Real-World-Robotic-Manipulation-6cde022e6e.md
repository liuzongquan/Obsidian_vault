---
title: "RoboTrack: Point Tracking for Real-World Robotic Manipulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35306"
tags: ["RoboTrack", "点跟踪", "机器人操作"]
---

# RoboTrack: Point Tracking for Real-World Robotic Manipulation

发布RoboTrack操作点跟踪基准与1500万合成训练集，微调后达66.0 AJ。

[阅读原文](https://arxiv.org/abs/2611.35306)

## 内容

arXiv:2611.35306v2 Announce Type: replace
Abstract: Point trackers turn video into motion trajectories that robotic systems can rely on to learn from demonstrations and guide their manipulation. However, we find that off-the-shelf trackers with strong performance on established benchmarks struggle with the varied interactions and viewpoints of real-world manipulation. To address this gap, we introduce RoboTrack, a benchmark and training suite for point tracking in robotic manipulation. Our benchmark, RoboTrack-Bench, contains 307 real-world clips with 2,522 human-annotated tracks covering four robot embodiments and human manipulation from exocentric and egocentric views. Evaluation shows that many existing trackers achieve lower scores on RoboTrack-Bench than on prior robotics benchmarks, with even the strongest baseline achieving only 63.9 Average Jaccard (AJ), compared with 85.5 on RGB-Stacking and 70.5 on RoboTAP. To improve tracking in robotic manipulation, we extend the MolmoSpaces simulator to generate RoboTrack-15M, a synthetic training set of manipulation-aligned point tracks. We find that fine-tuning on this data improves RoboTrack-Bench by up to 2.1 AJ without hurting general-video tracking and yields state-of-the-art results on all robotics benchmarks, reaching 66.0 AJ on RoboTrack-Bench. Lastly, we demonstrate how point tracking can be applied to a realistic robotics task in a wet lab setting. Using point tracks from our fine-tuned tracker, a robot can transfer liquid between two vials in 17 of 20 trials despite occlusions, compared with at most 8 for flow- and mask-based alternatives.
