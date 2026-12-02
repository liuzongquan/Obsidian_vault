---
title: "DominoPlanner: Making Physical Dynamics Programmable in Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02403"
tags: ["DominoPlanner", "物理视频生成", "DominoChainBench"]
---

# DominoPlanner: Making Physical Dynamics Programmable in Video Generation

提出DominoPlanner把物理交互编译为可执行代码计划再驱动视频生成，并发布100K轨迹数据集与链式基准。

[阅读原文](https://arxiv.org/abs/2612.02403)

## 内容

arXiv:2612.02403v1 Announce Type: new
Abstract: Physically grounded video generation aims to synthesize visually realistic videos that faithfully obey physical laws. While existing approaches offer effective control over appearance and coarse motion, they struggle to model complex physical interactions and their underlying causal dependencies. To address this deficiency, we propose DominoPlanner, a framework that learns to compose code tools into physically grounded, executable plans, explicitly computing interactions and coordinating dependent events prior to video synthesis. To turn these symbolic plans into reliable generator inputs, we introduce PhyHarness to execute each plan and verify it against event specifications. It then routes the resulting numerical, structural, and appearance controls into frozen video generators across diverse conditioning modes. Training a planner to produce the verifiable plans requires supervision over tool execution. Therefore, we curate DominoPlanner-100K, a dataset of verified code tool trajectories and routing decisions. With it, we employ supervised finetuning to bootstrap tool composition and reinforcement learning to further refine decisions via solver feedback and selective video rollouts. Extensive experiments on PhyGenBench, VideoPhy-2, and the VBench-2.0 physics suite demonstrate consistent improvements across diverse general video generation backbones. To further evaluate cascading causal interactions beyond single events, we propose DominoChainBench, a benchmark of multistage event chains on which our method achieves substantial gains in causal consistency. In essence, physical reasoning becomes a policy over executable controls, shifting causal dynamics from implicit pixel prediction to verifiable code execution.
