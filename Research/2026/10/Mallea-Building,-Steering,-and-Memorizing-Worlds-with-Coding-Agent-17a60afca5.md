---
title: "Mallea: Building, Steering, and Memorizing Worlds with Coding Agent"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21283"
tags: ["Mallea", "代码世界模型", "视觉记忆"]
---

# Mallea: Building, Steering, and Memorizing Worlds with Coding Agent

论文提出 Mallea 系统，用编程 Agent 从文本构建可编辑可操控的世界，并为白盒对象保留可复用纹理记忆。

[阅读原文](https://arxiv.org/abs/2610.21283)

## 内容

arXiv:2610.21283v1 Announce Type: new
Abstract: Code world models represent world dynamics through explicit state and executable rules. We investigate how to coordinate object representations, behavioral revisions, and visual memory within this formulation. We present Mallea, a system for building, steering, and memorizing worlds from text. A coding agent infers object interaction requirements from the prompt and jointly plans object structure, properties, and rules, favoring compact representations that support those requirements. The world evolves under the planned rules; optional user actions steer it, while text requests can edit properties or extend capabilities with unaffected state preserved. Object texture memory retains reusable appearance only for whitebox-defined objects and adapts it as those objects change. The program advances world state, while a generative renderer combines current structure with remembered appearance. By organizing construction, intervention, and memory around the same objects, Mallea conditions subsequent observations on the latest state and compatible appearance. Project page: https://lxycopper.github.io/Mallea.
