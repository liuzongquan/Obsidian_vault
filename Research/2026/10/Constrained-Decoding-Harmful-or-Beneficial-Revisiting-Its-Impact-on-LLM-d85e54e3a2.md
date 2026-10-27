---
title: "Constrained Decoding: Harmful or Beneficial? Revisiting Its Impact on LLM Performance"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.35328"
tags: ["约束解码", "推理性能", "有效性约束"]
---

# Constrained Decoding: Harmful or Beneficial? Revisiting Its Impact on LLM Performance

将约束解码分为格式、有效性与推理三类，理论加实证表明表面性能下降多源于提示与输出格式不等价，有效性约束反而提升可靠性。

[阅读原文](https://arxiv.org/abs/2610.35328)

## 内容

arXiv:2610.35328v1 Announce Type: new
Abstract: Constrained decoding guarantees that Large Language Models (LLMs) produce outputs conforming to predefined formats, but is often assumed to inherently degrade reasoning. We examine this assumption through a taxonomy of three constraint types: \emph{format constraints}, which enforce output structure; \emph{validity constraints}, which mask invalid answer; and \emph{reasoning constraints}, which restrict reasoning trajectories. We theoretically show that appropriate constraints can preserve or improve performance by eliminating invalid paths. Across four model families and eleven open-source models, causal ablations on diverse benchmarks using state-of-the-art constrained decoding strategies reveal that apparent performance degradation largely stems from non-equivalent prompting and output formats rather than from decoder-level masking. Meanwhile, validity constraints improve reliability and extractability by eliminating invalid answers, while reasoning constraints can improve reasoning and, consequently, accuracy when they enforce beneficial trajectories. These findings show that the impact of constrained decoding depends on the type of constraint and the output space it removes. Our code is available.
