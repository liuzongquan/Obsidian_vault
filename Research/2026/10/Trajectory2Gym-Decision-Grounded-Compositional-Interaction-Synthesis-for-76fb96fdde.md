---
title: "Trajectory2Gym: Decision-Grounded Compositional Interaction Synthesis for Tool-Use Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33568"
tags: ["Trajectory2Gym", "工具调用Agent"]
---

# Trajectory2Gym: Decision-Grounded Compositional Interaction Synthesis for Tool-Use Agents

论文提出Trajectory2Gym，围绕覆盖不足的组合结构构造可执行交互并仅从有据决策提取监督，在五个Qwen3规模上使Tau1、Tau2、BFCL三基准均值提升16.9-29.8点。

[阅读原文](https://arxiv.org/abs/2610.33568)

## 内容

arXiv:2610.33568v1 Announce Type: new
Abstract: Successful tool-use trajectories are not necessarily useful supervision. Even successful interactions may underrepresent multi-step dependencies or contain actions that are unjustified by the information visible to the agent at decision time. We identify two coupled requirements for effective trajectory supervision: compositional coverage, so that important observation-action dependencies are represented, and decision grounding, so that each supervised action is supported by the learner-visible interaction history. We introduce Trajectory2Gym, which constructs executable interactions around under-supported compositional structures and derives supervision only from grounded decisions in their realized executions. Structural-support selection allocates the resulting experience, while parent-normalized supervised fine-tuning preserves the semantic interaction as the unit of training weight. This reframes trajectory generation as the deliberate construction of learnable interaction experience, rather than the collection of successful trajectories. Across five Qwen3 scales, Trajectory2Gym improves Tau1, Tau2, and BFCL at every tested scale, increasing the equal-weight three-benchmark mean by 16.9-29.8 percentage points. The gains are strongest in stateful and multi-turn interaction, where later decisions depend on earlier observations and feedback. Our results suggest that scaling tool-use agents depends not only on collecting more successful trajectories, but on constructing interactions whose dependencies are represented and whose decisions are learnable from the agent's visible history.
