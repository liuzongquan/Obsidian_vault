---
title: "Test-Time Scaling with Diffusion Language Models via Reward-Guided Stitching"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 84
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.22871"
tags: ["DiffStitch", "测试时扩展", "过程奖励模型"]
---

# Test-Time Scaling with Diffusion Language Models via Reward-Guided Stitching

提出扩散推理拼接框架，用过程奖励模型拼接步骤，六项数理编码任务准确率最高提升23.8%。

[阅读原文](https://arxiv.org/abs/2602.22871)

## 内容

arXiv:2602.22871v2 Announce Type: replace-cross
Abstract: Reasoning with large language models often benefits from generating multiple chains-of-thought, but existing aggregation strategies are typically trajectory-level (e.g., selecting the best trace or voting on the final answer), discarding useful intermediate work from partial or "nearly correct" attempts. We propose Stitching Noisy Diffusion Thoughts, a self-consistency framework that turns cheap diffusion-sampled reasoning into a reusable pool of step-level candidates. Given a problem, we (i) sample many diverse, low-cost reasoning trajectories using a masked diffusion language model, (ii) score every intermediate step with an off-the-shelf process reward model (PRM), and (iii) stitch these highest-quality steps across trajectories into a composite rationale. This rationale is then used to recompute only the final answer. This modular pipeline separates exploration (diffusion) from evaluation and solution synthesis, avoiding monolithic unified hybrids while preserving broad search. Across math reasoning benchmarks, we find that step-level recombination is most beneficial on harder problems, and ablations highlight the importance of the final solver in converting stitched but imperfect rationales into accurate answers. Using low-confidence diffusion sampling with parallel, independent rollouts, our training-free framework improves average accuracy by up to 23.8% across six math and coding tasks. At the same time, it achieves up to a 1.8x latency reduction relative to both traditional diffusion models (e.g., Dream, LLaDA) and unified architectures (e.g., TiDAR). The code is available https://github.com/roymiles/diffusion-stitching
