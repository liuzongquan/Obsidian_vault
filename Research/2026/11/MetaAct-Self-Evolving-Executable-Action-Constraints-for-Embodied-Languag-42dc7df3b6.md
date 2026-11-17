---
title: "MetaAct: Self-Evolving Executable Action Constraints for Embodied Language Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20655"
tags: ["MetaAct", "GEAR", "具身Agent"]
---

# MetaAct: Self-Evolving Executable Action Constraints for Embodied Language Agents

论文提出MetaAct从执行反馈合成可执行动作约束，ScienceWorld违规率70%降至0%，WebShop 40%降至1%。

[阅读原文](https://arxiv.org/abs/2611.20655)

## 内容

arXiv:2611.20655v1 Announce Type: new
Abstract: Self-evolving language agents have emerged as a promising paradigm for continuously improving agent behavior through experience. However, most existing approaches evolve textual artifacts, which can influence action preferences but cannot reliably enforce action admissibility in embodied environments with discrete and often irreversible actions. We propose MetaAct, which shifts self-evolution from textual guidance to executable action constraints by synthesizing GEAR (Grounded Executable Action Rules) from execution feedback. Each rule is represented as a typed specification, compiled into a deterministic guard, and validated offline through trajectory replay without additional model calls or environment interactions. Across four benchmarks, MetaAct improves task performance; on ScienceWorld and WebShop, violations drop from 70% to 0% and 40% to 1%, with score gains of +10.1 and +8.0. Our code is available at https://github.com/BaiCubed/MetaAct.
