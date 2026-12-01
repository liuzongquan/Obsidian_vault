---
title: "MOSAIC-VLA: Merged Visual Tokens Need Their Weight Back"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40787"
tags: ["MOSAIC-VLA", "视觉Token合并", "VLA加速"]
---

# MOSAIC-VLA: Merged Visual Tokens Need Their Weight Back

识别视觉token合并的读出稀释问题，加入计数偏置校正后LIBERO成功率由12.0%升至67.5%。

[阅读原文](https://arxiv.org/abs/2611.40787)

## 内容

arXiv:2611.40787v1 Announce Type: cross
Abstract: Visual token merging accelerates vision-language-action (VLA) policies but can reduce the attention allocated to retained visual information. A representative of multiple patches contributes only one attention key, reducing the region's attention weight relative to unchanged nonvisual tokens. We identify this effect as readout dilution and isolate its impact on closed-loop control in $\pi\_{0.5}$ and OpenVLA-OFT. Reducing visual attention while retaining all tokens roughly halves LIBERO success. Conversely, adding the log member count to uniformly merged tokens' attention logits raises $\pi\_{0.5}$ success from 12.0% to 67.5% at 16 tokens per camera, without changing the merged representations. An attention-mass decomposition separates a query-independent count deficit from a representation-dependent residual. Experiments further show that encoder-only correction cannot substitute for correction along the policy's readout paths, where visual and nonvisual keys compete. These findings motivate MOSAIC-VLA, a training-free compressor that combines a parameter-free count bias across all visual readout paths with an adaptive spatial partition to reduce merging distortion. With 75% fewer visual tokens, MOSAIC-VLA keeps average LIBERO success within 0.8 percentage points of the uncompressed policy in both families, with a $1.7$-$1.8\times$ request-level speedup. Across two real-robot tasks with 100 trials per configuration in total, uniform merging succeeds once, count correction raises this to 30 successes, and the full method reaches 85, compared with 81 for the uncompressed policy.
