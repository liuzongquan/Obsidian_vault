---
title: "Train Short, Inference Long: Training-Free Horizon Extension for Autoregressive Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.14027"
tags: ["FLEX", "自回归视频", "长度外推"]
---

# Train Short, Inference Long: Training-Free Horizon Extension for Autoregressive Video Generation

提出免训练FLEX，通过频域3D RoPE调制、反相噪声采样与注意力汇聚，实现自回归视频6至12倍长度外推。

[阅读原文](https://arxiv.org/abs/2602.14027)

## 内容

arXiv:2602.14027v4 Announce Type: replace
Abstract: Autoregressive (AR) video diffusion models such as CausVid and Self Forcing enable efficient long-video generation through chunk-wise rollout with local sliding-window attention, yet suffer from visual degradation, appearance drift, and motion collapse beyond their training horizons. From a long-context sequence modeling perspective, we identify two underexplored inference-time bottlenecks in AR video length extrapolation. First, scarce high-quality long-video data and high training costs restrict video models to short training horizons. Consequently, low-frequency dimensions of 3D temporal RoPE remain under-exposed during training, inducing stronger spectral bias than in LLMs and hindering direct transfer of LLM context-extension methods. Second, both standard independent noise initialization and consistency-oriented methods with positive inter-frame correlation lack high-frequency dynamic priors to counter motion decay over long rollouts. To address these issues, we propose FLEX (Frequency-aware Length EXtension), a training-free, plug-and-play inference framework comprising three complementary components. Frequency-aware 3D RoPE modulation interpolates under-exposed low frequencies while extrapolating well-exposed high frequencies. Antiphase Noise Sampling (ANS) introduces negative intra-chunk correlation to inject high-frequency motion priors at initialization. An inference-only attention sink works with RoPE modulation to anchor global consistency. Experiments on Self Forcing and CausVid show substantial gains in long-horizon synthesis, with Self Forcing + FLEX matching or surpassing both training-free and training-based baselines on VBench-Long at $6\times$ to $12\times$ length extrapolation. Additional evaluations on Krea-14B and minute-level generation with LongLive demonstrate strong generalization across model scales, inference pipelines, and native long-video generators.
