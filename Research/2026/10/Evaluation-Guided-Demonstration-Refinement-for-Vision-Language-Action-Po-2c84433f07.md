---
title: "Evaluation-Guided Demonstration Refinement for Vision-Language-Action Policies: The Winning Entry in the MetaFine Open Competition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36765"
tags: ["MetaFine", "VLA策略", "示范精炼"]
---

# Evaluation-Guided Demonstration Refinement for Vision-Language-Action Policies: The Winning Entry in the MetaFine Open Competition

针对MetaFine五任务微调π0.5策略，通过示范修订与专家续接迭代，最终以96.66分排名第一。

[阅读原文](https://arxiv.org/abs/2610.36765)

## 内容

arXiv:2610.36765v1 Announce Type: new
Abstract: We fine-tuned a separate $\pi\_{0.5}$ policy for each of the five tasks in the MetaFine Open Competition, with a task-specific training mixture and number of actions executed per prediction. Training started from the official demonstrations and expert procedures. Local evaluation exposed recurring grasping, pushing, and insertion failures. We addressed them by revising the demonstrated motions and by adding expert continuations from states the policy reached, while keeping nominal demonstrations in training. Checkpoints were compared on every instruction, so that a gain on one instruction could not hide a loss on another. Our submission, MAI, ranked first overall with a score of 96.66.
