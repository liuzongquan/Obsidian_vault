---
title: "PONIX: Pseudo-Task-Free Continual Adaptation of Vision-Language-Action Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01467"
tags: ["PONIX", "持续学习", "VLA模型"]
---

# PONIX: Pseudo-Task-Free Continual Adaptation of Vision-Language-Action Models

提出免样本的伪任务无关持续学习框架PONIX，通过方差感知专家路由适配VLA模型并保留旧技能。

[阅读原文](https://arxiv.org/abs/2612.01467)

## 内容

arXiv:2612.01467v1 Announce Type: cross
Abstract: Vision-language-action (VLA) models must continually adapt to new tasks while preserving previously learned capabilities. Robotic demonstrations are typically collected in a task-directed manner, grouping demonstrations of the same task, but maintaining globally consistent task identities imposes an additional coordination burden. Motivated by this collection structure, we formulate pseudo-task-free continual learning (PTFCL), where the stream retains within-batch task homogeneity and temporal persistence while task identities and boundary signals are withheld. We introduce PONIX (Pseudo-task-free ONline Inferred eXperts), a simple, exemplar-free method that leverages pretrained VLA representations for variance-aware expert routing and batch homogeneity to guide expert expansion. On LIBERO and Meta-World with GR00T, $\pi\_0$, and SmolVLA, PONIX achieves competitive task-acquisition success and sustained performance under PTFCL compared with oracle-task-ID adaptation. PONIX also achieves higher overall performance than reservoir experience replay without retaining exemplars. Under paraphrased task revisitation, PONIX recognizes recurring tasks and achieves higher overall performance than the baselines. On a real robot, PONIX learns and retains manipulation skills while separating distinct tasks with identical instructions and recognizing recurring tasks under unchanged or paraphrased instructions. Project page: https://bigmbigk.github.io/ponix
