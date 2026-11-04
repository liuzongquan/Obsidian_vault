---
title: "DuoBench: A Reproducible Benchmark for Bimanual Manipulation in Simulation and the Real World"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.11901"
tags: ["DuoBench", "双臂操作", "机器人基准"]
---

# DuoBench: A Reproducible Benchmark for Bimanual Manipulation in Simulation and the Real World

发布FR3 Duo平台双臂操作基准，含11项任务与阶段式评测，并揭示仿真与真实共享的失败模式。

[阅读原文](https://arxiv.org/abs/2606.11901)

## 内容

arXiv:2606.11901v2 Announce Type: replace-cross
Abstract: Bimanual robot systems substantially expand manipulation capabilities, but coordinating two arms introduces additional control complexity and failure modes that are not well captured by existing benchmarks. We introduce DuoBench, an extensible benchmarking framework for bimanual manipulation policies on the FR3 Duo platform. DuoBench comprises eleven tasks spanning four coordination categories, implemented in simulation and partially replicated in the real world through reproducible task recipes with 3D-printable assets. In addition, we propose a stage-based evaluation scheme that supports fine-grained semantic failure analysis beyond binary success. It includes stage-conditional pass rates with confidence intervals as well as human-teleoperated datasets for all benchmark tasks. We benchmark several imitation-learning and vision-language-action policies in simulation and on real hardware. Our results show that current policies remain challenged by bimanual manipulation, particularly at the beginning of interaction, during parallel arm execution, and in sim-to-real transfer settings. We further find that simulation reveals the same failure modes as real-world experiments. DuoBench provides a reproducible testbed for analyzing them and studying future methods for dual-arm policy learning. Code, datasets, and videos are available at https://duobench.github.io
