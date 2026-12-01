---
title: "A Spectral Perspective on Catastrophic Forgetting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38717"
tags: ["灾难性遗忘", "谱边缘", "权重矩阵"]
---

# A Spectral Perspective on Catastrophic Forgetting

用随机矩阵理论定位灾难性遗忘中的谱边缘，发现后续任务权重变化集中于继承的上边缘，保护该区域可减遗忘。

[阅读原文](https://arxiv.org/abs/2611.38717)

## 内容

arXiv:2611.38717v1 Announce Type: cross
Abstract: Neural networks trained on a sequence of tasks can learn each new one well, yet their performance often drops on previously learned tasks. This phenomenon, known as catastrophic forgetting, has been studied extensively, but it remains unclear where earlier learning is stored in a network's weight matrices and why later training disrupts it. To locate this interference in the weights, we use the Marchenko-Pastur law from random matrix theory to establish a reference range for the singular values of each weight matrix. We call the directions whose singular values lie outside this range the spectral edge. Across control, vision, and language tasks, undoing weight changes that involve the edge raises loss on the newly learned task and partly restores performance on earlier ones, more so than undoing rank-matched bulk-involving changes. Moreover, we show that many of the edge modes formed during earlier tasks remain in the edge across subsequent task endpoints. Although the majority of singular directions remain in the bulk, a new task's inputs and errors project strongly onto the inherited upper edge, even before training on that task begins. We find that subsequent weight changes are disproportionately concentrated in the inherited upper edge. Protecting the spectral edge reduces forgetting more than protecting an equal number of bulk directions, while still allowing new tasks to be learned in our continual learning tests. Memory and new learning thus draw disproportionately on the same spectral edge.
