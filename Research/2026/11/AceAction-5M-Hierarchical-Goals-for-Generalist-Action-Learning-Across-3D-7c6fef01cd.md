---
title: "AceAction-5M: Hierarchical Goals for Generalist Action Learning Across 3D Game Worlds"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04241"
tags: ["AceAction", "VLA数据集", "游戏世界"]
---

# AceAction-5M: Hierarchical Goals for Generalist Action Learning Across 3D Game Worlds

发布跨多个3D游戏的人类游玩VLA数据集AceAction，用层级目标标注，500条轨迹人工审计通过率95.8%。

[阅读原文](https://arxiv.org/abs/2611.04241)

## 内容

arXiv:2611.04241v3 Announce Type: replace
Abstract: Video games provide a practical setting for collecting vision-language-action (VLA) data, whose acquisition in physical environments is costly. Existing datasets, however, remain limited by restricted game coverage, sparse language supervision, or temporal hierarchies that do not necessarily reflect changes in task objectives. We introduce AceAction, a dataset of human gameplay across multiple 3D games for learning skill composition and subgoal transitions. AceAction organizes demonstrations around complete tasks, linking overall instructions, ordered subgoals, and local skill instructions to temporally aligned visual observations and keyboard-and-mouse actions. To construct these annotations, we develop a vision-language model pipeline that identifies subgoals from changes in objectives or interaction targets, anchors navigation goals to visually recognizable waypoints, and composes adjacent subgoals into task instructions. The resulting demonstrations cover navigation, reconnaissance, combat, interaction, and recovery, with explicit stage boundaries that connect task progression to fine-grained control. We assess annotation quality through model-based verification and human inspection. An audit of 500 trajectories yields a 95.8% pass rate across independent reviewer assessments. AceAction provides a data foundation for studying how agents execute, combine, and switch skills to follow complex instructions in dynamic game environments.
