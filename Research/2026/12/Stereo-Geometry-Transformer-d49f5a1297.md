---
title: "Stereo Geometry Transformer"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01501"
tags: ["SGT", "立体匹配", "零样本泛化"]
---

# Stereo Geometry Transformer

提出全分辨率立体匹配大模型Stereo Geometry Transformer，用简化Laplace混合损失稳定不确定性预测，零样本Bad-1误差降低42.3%。

[阅读原文](https://arxiv.org/abs/2612.01501)

## 内容

arXiv:2612.01501v1 Announce Type: new
Abstract: We present Stereo Geometry Transformer (SGT), a large transformer for full-resolution stereo matching with strong zero-shot generalization. Despite the success of transformers in 3D vision, effective model scaling for full-resolution stereo matching remains challenging. SGT retains simple geometric guidance and uses standard vision transformer architectures for disparity initialization and iterative refinement, maintaining dense features, recurrent states, and disparity predictions at full image resolution. Our analysis identifies refinement as a key performance bottleneck and guides the development of an effective scaling strategy. Naively increasing model capacity, however, can destabilize training. We therefore introduce a simplified mixture-of-Laplace loss that improves the conditioning of uncertainty prediction, stabilizing optimization and enabling more effective model scaling. Extensive experiments demonstrate state-of-the-art results in both zero-shot and in-domain evaluations on standard stereo benchmarks. In particular, SGT reduces zero-shot Bad-1 error by 42.3\% on the ETH3D test leaderboard relative to the strongest compared baseline.
