---
title: "Sparkle: Realizing Lively Instruction-Guided Video Background Replacement via Decoupled Guidance"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.06535"
tags: ["Sparkle", "视频背景替换", "数据集"]
---

# Sparkle: Realizing Lively Instruction-Guided Video Background Replacement via Decoupled Guidance

构建解耦前景/背景引导的数据管线，发布约14万视频对Sparkle数据集与基准，背景替换优于现有基线。

[阅读原文](https://arxiv.org/abs/2605.06535)

## 内容

arXiv:2605.06535v2 Announce Type: replace-cross
Abstract: In recent years, open-source efforts like Senorita-2M have propelled video editing toward natural language instruction. However, current publicly available datasets predominantly focus on local editing or style transfer, which largely preserve the original scene structure and are easier to scale. In contrast, Background Replacement, a task central to creative applications such as film production and advertising, requires synthesizing entirely new, temporally consistent scenes while maintaining accurate foreground-background interactions, making large-scale data generation significantly more challenging. Consequently, this complex task remains largely underexplored due to a scarcity of high-quality training data. This gap is evident in poorly performing state-of-the-art models, e.g., Kiwi-Edit, because the primary open-source dataset that contains this task, i.e., OpenVE-3M, frequently produces static, unnatural backgrounds. In this paper, we trace this quality degradation to a lack of precise background guidance during data synthesis. Accordingly, we design a scalable pipeline that generates foreground and background guidance in a decoupled manner with strict quality filtering. Building on this pipeline, we introduce Sparkle, a dataset of ~140K video pairs spanning five common background-change themes, alongside Sparkle-Bench, the largest evaluation benchmark tailored for background replacement to date. Experiments demonstrate that our dataset and the model trained on it achieve substantially better performance than all existing baselines on both OpenVE-Bench and Sparkle-Bench. Our proposed dataset, benchmark, model, as well as the full data generation pipeline, are fully open-sourced at https://showlab.github.io/Sparkle/.
