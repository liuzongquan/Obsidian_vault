---
title: "Code2Figure: Generating Implementation-Faithful and Controllable Method Figures from Research Code"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40508"
tags: ["Code2Figure", "方法图生成", "科研代码"]
---

# Code2Figure: Generating Implementation-Faithful and Controllable Method Figures from Research Code

提出Code2Figure，从研究代码生成实现忠实的方法图，并发布550篇论文基准，31.5%作者原图与代码矛盾。

[阅读原文](https://arxiv.org/abs/2611.40508)

## 内容

arXiv:2611.40508v1 Announce Type: cross
Abstract: As coding agents rapidly generate and edit research implementations, researchers increasingly lose their grasp of their own methods. Method figures can restore this grasp, but scientific figure generation reduces manual effort without aligning figures with the code, and software structure visualization draws design diagrams from the code without organizing them for scientific readability. To address both, we introduce Code2Figure, which generates method figures from research repositories via a figure graph, a hierarchy of scientific components and relations grounded in the source code and optionally informed by paper text. We also introduce Code2FigureBench, a benchmark of 550 published papers. Since 31.5\% of author-created figures contradict the released code, the benchmark avoids treating them as scientific ground truth, measuring implementation faithfulness under 3,300 controlled code modifications, scope controllability using code-verified checklists at four levels of detail, and visual quality against author-created figures. Code2Figure outperforms ten baselines on all three requirements, while its figure graphs achieve high scientific content coverage and evidence support.
