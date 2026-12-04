---
title: "VisualPatchWorld: Code LLMs as Hypothesis Generators for Executable World Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.25236"
tags: ["VisualPatchWorld", "世界模型", "代码LLM"]
---

# VisualPatchWorld: Code LLMs as Hypothesis Generators for Executable World Models

让代码LLM生成参数化可执行世界模型并按留出误差选择，仿真状态达91.8%，RGB重规划87.6%。

[阅读原文](https://arxiv.org/abs/2607.25236)

## 内容

arXiv:2607.25236v2 Announce Type: replace
Abstract: World models predict how an environment evolves under action so agents can plan. Neural latent models learn this from pixels, leaving dynamics implicit, whereas simulators expose laws written by hand. Prompting a code LLM for a single executable program and repairing it often matches one-step transitions with the wrong qualitative law. VisualPatchWorld turns visual observations into scene graphs, prompts a code LLM once for a family of parametric programs, fits constants numerically on offline traces, and selects by held-out rollout error. On contact-rich tasks, a later revision stage pairs physics-tested LLM solvers with geometry recovered from the traces. Across four control domains and three open-weight LLMs, VisualPatchWorld beats six code world model baselines, reaching a 91.8% mean over three LLM runs on simulator state and 90.8% in live RGB replanning without human-written physics, near the 96.2% simulator ceiling. Under a fair RGB-only protocol with zero simulator state in fitting or planning, it averages 87.6%, ahead of pixel world models including LeWM at 85.8%. A verified solver helps only when the traces contain the events it models.
