---
title: "RoTA-Bench: Evaluating 3D Spatial Reasoning through Interactive Projection Alignment"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17665"
tags: ["RoTA-Bench", "3D空间推理", "投影对齐"]
---

# RoTA-Bench: Evaluating 3D Spatial Reasoning through Interactive Projection Alignment

提出RoTA-Bench通过交互式3D到2D投影对齐评估空间推理，GPT-5.6-Sol仅解出17%，而20名人类被试全部完成。

[阅读原文](https://arxiv.org/abs/2610.17665)

## 内容

arXiv:2610.17665v2 Announce Type: new
Abstract: Can vision-language models turn 2D observations into 3D understanding that supports precise action? This requires inferring object geometry, anticipating the effects of rotation, and refining actions through visual feedback. We introduce RoTA-Bench to evaluate these abilities through interactive 3D-to-2D projection alignment. Given a target silhouette, a model observes a rotated object and chooses successive rotations to recover the target projection within a limited action budget. Our automated pipeline constructs silhouette-preserving 3D objects from 2D icons and uses reversible initialization to guarantee solvability, yielding 674 tasks and a stratified 100-task test set. Empirically, we find that (i) a substantial human-model gap persists: GPT-5.6-Sol succeeds on only 17% of tasks, whereas 20 undergraduate participants collectively complete the test set four times with a 100% success rate; (ii) image-space and pose-space progress can diverge: at matched states, the model more often improves silhouette overlap while worsening pose alignment than humans (19.4% vs. 10.9%); and (iii) fine-grained control is sensitive to interaction history: removing it leaves 96.8% of the model's actions at a coarse 30-degree step size and sharply reduces observed task success. These findings highlight the challenge of converting visual evidence into precise 3D control, beyond recognizing or matching individual images.
