---
title: "Collaborative Forcing: eRank-Guided Burst Scheduling for Autoregressive Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37541"
tags: ["Collaborative Forcing", "自回归视频", "eRank调度"]
---

# Collaborative Forcing: eRank-Guided Burst Scheduling for Autoregressive Video Generation

提出Collaborative Forcing免训练框架，用Draft-Target协作与eRank调度加速自回归视频生成。

[阅读原文](https://arxiv.org/abs/2611.37541)

## 内容

arXiv:2611.37541v1 Announce Type: new
Abstract: Collaborative Forcing is a training-free framework that coordinates a smaller Draft and a larger Target for autoregressive video generation. RankPulse detects relative drops in the effective rank of Draft features and schedules later Target bursts within a fixed budget. StateBridge reuses Draft's native KV cache and incorporates missing Target outputs. FuseStep combines that prefill with the first resumed denoising step. On one H200 per video, we pair Krea Realtime 14B with Self-Forcing, Rolling Forcing, and LongLive at 15 and 30 seconds. The original 128-prompt, three-seed evaluation yields 1.84-2.21x speedups over pure Target through video encoding. Rolling Forcing at 15 seconds gains 1.35 VBench points at 1.88x speedup. A later 384-pair LongLive 15-second rerun yields 1.79x speedup and scores 2.79 points below Target.
