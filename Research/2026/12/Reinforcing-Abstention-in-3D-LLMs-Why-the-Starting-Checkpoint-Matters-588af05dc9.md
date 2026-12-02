---
title: "Reinforcing Abstention in 3D-LLMs: Why the Starting Checkpoint Matters"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00442"
tags: ["3D-LLM", "GRPO", "弃答"]
---

# Reinforcing Abstention in 3D-LLMs: Why the Starting Checkpoint Matters

在多个3D-LLM上用GRPO提升对不可解问题的弃答能力，发现效果强烈依赖初始检查点与提问措辞。

[阅读原文](https://arxiv.org/abs/2612.00442)

## 内容

arXiv:2612.00442v1 Announce Type: new
Abstract: A 3D large language model (3D-LLM) can describe a point cloud yet still answer questions that the scene cannot support. We investigate whether reinforcement learning can improve abstention on unsolvable questions while preserving accuracy on solvable questions. Across recent 3D-LLMs, we apply the same group-relative policy optimization (GRPO) recipe and reward to released and fine-tuned checkpoints. We measure dual accuracy, the fraction of paired prompts for which the model answers the solvable question correctly and abstains on its unsolvable counterpart. We evaluate three sets of point cloud datasets coupled with unsolvable questions: 3D-FRONT, Crops3D, and Grocery-in-the-Wild (GIW529). We found that abstention after GRPO depends on both the starting checkpoint and prompt wording. With bare prompts, ShapeLLM's GIW529 dual accuracy stays low from a released start and high when the fine-tune already abstains. Explicit permission to abstain raises dual accuracy to solvable-question accuracy for several checkpoints, with little effect on human responses. To support reproducibility, we grade model and human responses with the same open-weight judge, gpt-oss-120b. Once models abstain reliably, errors on solvable questions often account for the remaining gap to human performance.
