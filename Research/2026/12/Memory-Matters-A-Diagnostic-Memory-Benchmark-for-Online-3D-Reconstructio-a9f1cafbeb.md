---
title: "Memory Matters: A Diagnostic Memory Benchmark for Online 3D Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04706"
tags: ["Memo3R", "在线3D重建", "记忆基准"]
---

# Memory Matters: A Diagnostic Memory Benchmark for Online 3D Reconstruction

提出诊断性基准Memo3R，从持续性、可塑性、鲁棒性与紧凑性四方面评估在线3D重建的记忆机制。

[阅读原文](https://arxiv.org/abs/2612.04706)

## 内容

arXiv:2612.04706v1 Announce Type: new
Abstract: Feed-forward online 3D reconstruction relies on memory to maintain scene information over long observation streams. However, existing benchmarks primarily measure reconstruction accuracy, offering limited insight into how memory retains history, adapts to scene changes, resists unreliable observations, and handles redundant inputs. We introduce Memo3R, a diagnostic benchmark evaluating four complementary memory capabilities: persistence, plasticity, robustness, and compactness. Through controlled protocols measuring within-method performance changes, we evaluate reconstruction methods with diverse memory mechanisms. Our results reveal trade-offs: explicit memories generally exhibit stronger long-term retention and corruption resistance, whereas compressed memories often adapt more readily to scene changes. Increasing memory capacity does not necessarily improve adaptation. Memo3R provides a reusable framework for diagnosing these trade-offs and guiding future memory design.
