---
title: "CRAFT: Forgetting-Aware Intervention-Based Adaptation for Continual Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.05732"
tags: ["CRAFT", "持续学习", "灾难性遗忘"]
---

# CRAFT: Forgetting-Aware Intervention-Based Adaptation for Continual Learning

提出CRAFT持续学习框架，冻结LLM权重并学习隐藏表示低秩干预，提升性能并减少遗忘。

[阅读原文](https://arxiv.org/abs/2605.05732)

## 内容

arXiv:2605.05732v3 Announce Type: replace-cross
Abstract: Large language models (LLMs) can learn new tasks through fine-tuning, but learning tasks sequentially often leads to catastrophic forgetting of earlier ones. This paper proposes CRAFT, a continual learning framework that keeps model weights frozen and instead learns low-rank interventions on hidden representations. Similar tasks share an intervention to help knowledge transfer, with similarity judged by how each task alters the model's output distribution rather than by a learned gating network. Within a shared intervention, a Kullback-Leibler (KL) penalty keeps each new task close to the intervention's existing behavior, which limits forgetting of earlier tasks, while a small, task-private intervention in the deepest layers preserves dedicated capacity that later tasks cannot overwrite. The learned interventions also make it possible to identify the task at test time, so task identity labels are not needed. Across multiple benchmarks and model scales, CRAFT improves overall performance and reduces forgetting compared with strong LoRA-based methods, while remaining robust to task ordering.
