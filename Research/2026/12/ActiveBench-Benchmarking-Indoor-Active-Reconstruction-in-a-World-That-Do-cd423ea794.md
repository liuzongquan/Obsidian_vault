---
title: "ActiveBench: Benchmarking Indoor Active Reconstruction in a World That Does Not Wait"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04350"
tags: ["ActiveBench", "主动重建", "RAUM"]
---

# ActiveBench: Benchmarking Indoor Active Reconstruction in a World That Does Not Wait

ActiveBench引入未知边界、动态干扰与共享实时时钟的主动重建基准，RAUM为首个仅用RGB-IMU边飞边规划的参考系统。

[阅读原文](https://arxiv.org/abs/2612.04350)

## 内容

arXiv:2612.04350v1 Announce Type: new
Abstract: Active 3D reconstruction has advanced quickly, yet most methods are developed and compared under favorable assumptions about the environment, sensing, and the clock: scenes are static with known bounds, camera poses and depth are provided, and budgets omit in-place rotation or planning time. However, in deployment, how a method spends its time matters as much as how it selects views. We introduce ActiveBench, a simulation benchmark with unknown scene bounds, explicit sensing contracts, dynamic distractors and a shared live clock. The world, sensors, and drone remain active during compute, turn, and flight. To show this setting can be solved without privileged inputs, we introduce RAUM, to our knowledge the first RGB-IMU-only active reconstruction reference system that plans while it flies. Across 648 flights with identical compute and time budgets, RAUM achieves the highest average PSNR and scene coverage, despite baselines receiving ground-truth poses and depth. Its thinking overhead is 7-98$\times$ lower than that of the prior methods.
