---
title: "How to Interpret Agent Behavior"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.13625"
tags: ["Act*ONOMY", "行为分类", "轨迹分析"]
---

# How to Interpret Agent Behavior

提出Act*ONOMY，用扎根理论构建10动作、46子动作、120叶类的Agent运行行为分类法，并提供轨迹自动分析流水线。

[阅读原文](https://arxiv.org/abs/2605.13625)

## 内容

arXiv:2605.13625v2 Announce Type: replace
Abstract: Autonomous agents such as Claude Code and Codex now operate for hours or even days. Understanding their runtime behavior has become critical for downstream tasks such as diagnosing inefficiencies, fixing bugs, and ensuring better oversight. A primary way to gain this understanding is analyzing the reasoning trajectories and execution traces these agents generate. Yet such data remains in unstructured natural-language form, making it difficult for humans to interpret at scale. We introduce Act\*ONOMY, a taxonomy for describing and analyzing agent behavior at runtime. Act\*ONOMY has two components: (1) the taxonomy itself, developed through Grounded Theory and structured as a three-level hierarchy of 10 actions, 46 subactions, and 120 leaf categories; and (2) an open repository that hosts the living taxonomy, provides an automated analysis pipeline that applies it to agent trajectory analysis, and defines an extension protocol for customization and growth. Our experiments show that Act\*ONOMY can be used to compare behavioral profiles across agents and characterize a single agent's behavior across diverse trajectories, surfacing patterns indicative of failure modes. By providing a shared vocabulary, Act\*ONOMY aims to help agent researchers, designers, and deployment engineers interpret agent behavior more effectively and consistently, supporting further study of oversight and control.
