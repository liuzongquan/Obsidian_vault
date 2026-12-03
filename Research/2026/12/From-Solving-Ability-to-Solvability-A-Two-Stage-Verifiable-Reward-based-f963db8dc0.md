---
title: "From Solving Ability to Solvability: A Two-Stage Verifiable Reward-based Policy Optimization Framework for Math Word Problem Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03981"
tags: ["TVRPO", "应用题生成", "可验证奖励"]
---

# From Solving Ability to Solvability: A Two-Stage Verifiable Reward-based Policy Optimization Framework for Math Word Problem Generation

TVRPO两阶段训练求解器与生成器，用可验证奖励提升生成数学应用题的可解性。

[阅读原文](https://arxiv.org/abs/2612.03981)

## 内容

arXiv:2612.03981v1 Announce Type: new
Abstract: Automatically generating reliable math word problems (MWPs) is both important and challenging. Although recent approaches based on large language models (LLMs) have shown promising progress, they still struggle to guarantee the solvability of generated problems. In this paper, we investigate how the intrinsic problem-solving capabilities of LLMs affect solvability in MWP generation and propose a novel Two-stage Verifiable Reward-based Policy Optimization framework (TVRPO) for training a more reliable problem generation model. In Stage 1, we introduce Solver-Enhanced Policy Optimization (SEPO) to train a Problem Solver Model, termed ProSolver, with substantially enhanced problem-solving ability. In Stage 2, ProSolver is repurposed as a calibration reward model to guide the training of a Problem Generator Model, termed ProGenerator, through our proposed Generation-Calibrated Policy Optimization (GCPO) method. For both stages, we design new verifiable reward functions and use carefully curated small-scale datasets to guide the training process. Extensive experiments using various LLM backbones demonstrate that TVRPO consistently improves the generation of solvable MWPs compared with strong baselines. Our work highlights the promising potential of explicitly incorporating problem-solving ability into the generation of mathematically rigorous content.
