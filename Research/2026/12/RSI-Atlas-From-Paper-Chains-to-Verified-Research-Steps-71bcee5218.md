---
title: "RSI-Atlas: From Paper Chains to Verified Research Steps"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38294"
tags: ["RSI-Atlas", "递归自改进", "科研Agent"]
---

# RSI-Atlas: From Paper Chains to Verified Research Steps

构建Paper Atlas映射7317篇论文，并试点20个可验证研究步骤任务评估Codex/Claude Code。

[阅读原文](https://arxiv.org/abs/2611.38294)

## 内容

arXiv:2611.38294v1 Announce Type: new
Abstract: Recursive self-improvement asks AI systems to make research progress that later rounds can build on. We call the unit of such progress a verified research step: an improvement over a specific prior method, made under a frozen protocol and confirmed by an evaluator that runs the submitted code. This report asks whether the literature can supply tasks for such steps in quantity, whether current agents can take them, and what confirming a step requires. When a later paper on the same task and benchmark cites an earlier one and names a limitation of it, the later paper can serve as a hidden reference for a task that starts from the earlier one. The Paper Atlas maps 7,317 papers and places 4,959 in 630 task-dataset clusters that contain 1,236 citation chains, and a procedure turns a chain segment into a task. In a pilot of 20 tasks on six chains, Codex running GPT-6-Astra improved on the starting point in 12 tasks and Claude Code running Opus 5 in 10, plus 2 more after operators repaired the code. Which steps the agents took says more than how many. On tasks that ask for a cheaper method at fixed or bounded quality, 16 of 18 submissions improved, two after repairs. On tasks that ask for a better method, 8 of 18 comparable submissions did: 7 of 8 where the reference was more than 10% better than the starting point, none of 6 where a later paper was less than 4% better, and 1 of 4 where the reference value was the starting value. The submissions also separated metrics from claims. On the two chains where agents ran ablations, 3 of the 12 improvements came with an ablation that contradicted the proposed mechanism, and across the pilot 6 improvements took the same route as the reference. Finally, the size of a published step depended on the protocol. A verified step should therefore record, beside the metric, whether the agent's own controls support its explanation and whether its route is new.
