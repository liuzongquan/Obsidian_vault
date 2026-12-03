---
title: "Distilling Language Knowledge Across Generative Processes"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03006"
tags: ["CrossDLM", "扩散语言模型", "蒸馏"]
---

# Distilling Language Knowledge Across Generative Processes

提出CrossDLM用教师序列级评分监督双向重建，每模型约0.10B生成token即可把AR检查点转为扩散模型。

[阅读原文](https://arxiv.org/abs/2612.03006)

## 内容

arXiv:2612.03006v1 Announce Type: new
Abstract: Diffusion language models enable parallel text generation. Prior work has shown that distillation from pretrained autoregressive (AR) models offers a promising route to acquiring strong language capabilities. However, the causal-prefix supervision used in prior work does not fully account for the mismatch between the two generation processes: an AR teacher predicts from a left prefix, while a diffusion student reconstructs missing text using observed context on both sides. To address this mismatch, we introduce CrossDLM, a framework for distilling language knowledge across these generative processes. CrossDLM uses the teacher's sequence-level scores to evaluate candidate tokens in the context of subsequent text, providing supervision for bidirectional reconstruction. This supervision incorporates visible evidence while accounting for uncertainty in unresolved content. Shared teacher computation across token alternatives and aggregation over a small number of student-generated completions make this supervision practical. With on-policy self-distillation, CrossDLM converts pretrained AR checkpoints into DLMs using approximately 0.10B generated rollout tokens per model. It outperforms causal-prefix distillation across a range of benchmarks and model families.
