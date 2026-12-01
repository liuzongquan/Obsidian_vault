---
title: "ViRA: Agentic Recovery for Robust Video Understanding under Corruption"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40115"
tags: ["ViRA", "视频恢复Agent", "准确率升9.5"]
---

# ViRA: Agentic Recovery for Robust Video Understanding under Corruption

提出ViRA视频恢复Agent，按诊断-恢复-推理选择性修复退化区域，腐蚀视频准确率最高升9.5分。

[阅读原文](https://arxiv.org/abs/2611.40115)

## 内容

arXiv:2611.40115v1 Announce Type: new
Abstract: Video understanding models have achieved strong performance on clean, high-quality inputs, yet their robustness to real-world video degradations remains underexplored. In practice, videos are frequently affected by blur, noise, low illumination, haze, occlusion, and other spatially or temporally varying degradations that can obscure critical visual evidence and substantially impair downstream reasoning. Moreover, such degradations are often heterogeneous and localized, making uniform restoration both inefficient and potentially unnecessary. We introduce ViRA, a Video Recovery Agent that integrates visual recovery directly into the reasoning process. Rather than blindly enhancing an entire degraded video, ViRA follows a diagnose, restore, then reason paradigm that jointly determines whether recovery is necessary, which restoration tools to invoke, and where in the video each tool should be applied. Conditioned on both the video and the downstream query, ViRA selectively recovers only the temporal regions whose degradation obscures task-relevant evidence, and then reasons over the recovered observation. Across extensive experiments on Video-MME, STAR, and NExT-QA, diverse degradation types, and MLLM backbones, ViRA improves accuracy under corruption by 3.0 points on average and by up to 9.5 points over direct inference. Importantly, these robustness gains do not come at the expense of clean-input performance: ViRA preserves and can even slightly improve accuracy on uncorrupted videos.
