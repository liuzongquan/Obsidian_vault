---
title: "Waiting for G\\\"odel: Do Self-Improving Agents Improve at Improving?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06167"
tags: ["自我改进", "RSI评测", "agent harness"]
---

# Waiting for G\"odel: Do Self-Improving Agents Improve at Improving?

区分编辑器与目标角色测量递归自我改进能力，发现自修改提升任务表现但进化后的编辑器并不更善于改进。

[阅读原文](https://arxiv.org/abs/2612.06167)

## 内容

arXiv:2612.06167v1 Announce Type: new
Abstract: Recursive self-improvement (RSI) is a feedback loop in which improvements to a system also make it better at producing further improvements. As AI models contribute to the research and engineering behind their successors, measuring the strength of this feedback becomes increasingly important. Attempting to detect RSI by looking for accelerating benchmark performance can be misleading - benchmark improvements do not necessarily isolate changes in a system's ability to produce further improvements. We distinguish two roles of a self-improving agent: the editor making a modification and the target being modified. By comparing initial and self-modified agents as editors of the same targets, we can quantify a model's capability to recursively self-improve. We apply our evaluation method to the self-modification of agent harnesses across five models and three benchmarks. Our results show that self-modification improves validation task performance across all models, but evolved editors do not consistently produce better edits than their initial counterparts, even with explicit selection for editor advantage. They do, however, generate fewer tokens per edit. We revisit apparently conflicting evidence from prior work and find that a simple prompt change substantially narrows the reported advantage of evolved editors. By isolating changes in improving ability, our methodology can inform efforts to understand and steer recursive self-improvement.
