---
title: "ToolCraft: Learning State-Changing Manipulation Skills For Robotic Tool Use"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04995"
tags: ["ToolCraft", "工具使用技能", "运动基元"]
---

# ToolCraft: Learning State-Changing Manipulation Skills For Robotic Tool Use

提出ToolCraft从长时程示范中抽取可复用工具使用运动基元并构建技能空间，配合ToolCraftBench基准，在仿真与真机上都优于整体轨迹模仿基线。

[阅读原文](https://arxiv.org/abs/2612.04995)

## 内容

arXiv:2612.04995v1 Announce Type: cross
Abstract: Tool use is a long-standing challenge in robotics: tasks such as slicing, peeling, and mashing require robots to repeatedly transform objects while adapting to their geometry and material properties. Humans acquire such skills by observing others, reusing familiar movement patterns, and refining them through interaction. Inspired by seminal work in developmental psychology on repeated motor patterns in tool use, we model these behaviors as reusable motion primitives, factorizing them into where to act and how to interact. We introduce ToolCraft, which extracts these primitives from long-horizon demonstrations, organizes them in a compact skill space, and learns representative skill modes. At deployment, these modes support coarse-to-fine exploration on novel objects. We further introduce ToolCraftBench, a physics-based simulation benchmark for repeated tool-mediated object state changes. Across simulation experiments, ToolCraft outperforms monolithic trajectory imitation and fixed-primitive baselines, generalizes across action locations and novel tool geometries, and adapts to unseen objects with few interactions. Real-robot experiments further demonstrate that imperfect primitives recovered from human videos can initialize the skill space and be refined through interaction. These results support learned, reusable tool-use primitives as a data-efficient representation for object state change tasks. Project page: https://vision.cs.utexas.edu/projects/toolcraft
