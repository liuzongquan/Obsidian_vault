---
title: "Compression as an Action: Agentic Joint Restoration and Compression for Degraded Images"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39683"
tags: ["ARC", "图像修复", "压缩智能体"]
---

# Compression as an Action: Agentic Joint Restoration and Compression for Degraded Images

提出ARC把编解码器选择与放置作为智能体动作，联合盲修复与有损压缩，在MiO100上取得最低PieAPP。

[阅读原文](https://arxiv.org/abs/2611.39683)

## 内容

arXiv:2611.39683v1 Announce Type: new
Abstract: Lossy image compression and blind image restoration are typically optimized and executed separately. We introduce Agentic Restoration and Compression (ARC), a modular framework that treats codec selection, codec placement, and codec operating point as actions within an agentic image-restoration workflow. Compression differs from restoration because it intentionally reduces some quality measures to lower the bitrate. Within the execution-reflection loop, ARC jointly selects the codec and quality level using an objective that balances local distortion, no-reference quality, and output-relative bitrate. A budgeted search limits codec evaluations, while separate acceptance thresholds for restoration and compression permit bounded quality losses. The transmitted representation contains the codec bitstream together with the decoder-side restoration plan. On MiO100, ARC improves reconstruction quality over standalone codecs and achieves the lowest PieAPP among the evaluated compression pipelines across all three degradation groups, while performing competitively across a broad set of other metrics. Experiments on clean Kodak images expose a failure mode in which unnecessary restoration reduces fidelity. The framework supports additional codecs and rate-distortion trade-offs without retraining the restoration or compression models.
