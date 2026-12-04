---
title: "EditableWorlds: Editing Infinite Diffusion Worlds Without Retraining"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05581"
tags: ["EditableWorlds", "世界编辑", "免训练"]
---

# EditableWorlds: Editing Infinite Diffusion Worlds Without Retraining

提出免训练EditableWorlds，以种子加编辑历史表示扩散生成的无限世界，局部编辑仅重算81%-99%更少的窗口。

[阅读原文](https://arxiv.org/abs/2612.05581)

## 内容

arXiv:2612.05581v1 Announce Type: cross
Abstract: Diffusion models can generate large and diverse worlds, but making persistent edits to specific regions remains difficult. We introduce EditableWorlds, a training-free framework for making local, persistent edits to diffusion-generated worlds using natural language. EditableWorlds represents a world with a seed and an ordered edit history. It updates the desired region while reusing unaffected content and recomputing only the parts needed for the edit. In terrain experiments, EditableWorlds meets the fidelity criterion against full regeneration on the four scored edit families and roughly halves the median boundary score of feathered pasting. In terrain comparisons, EditableWorlds preserves every pixel outside the edit footprint, while full regeneration changes a median of 96.7\% of those pixels by at least one metre. Replay matches from-scratch output in all 100 tested edit histories. Local updates regenerate about 81\% to 99\% fewer windows than full regeneration across the tested edit sizes. We also study the trade-off between following an edit closely and preserving the character of the generated terrain. We extend the approach to a Stable Diffusion canvas and use edited Minecraft worlds to study embodied-agent learning. EditableWorlds offers a practical way to create and modify persistent worlds without retraining the underlying model.
