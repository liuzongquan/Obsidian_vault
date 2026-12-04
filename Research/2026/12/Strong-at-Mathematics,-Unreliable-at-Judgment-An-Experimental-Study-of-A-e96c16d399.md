---
title: "Strong at Mathematics, Unreliable at Judgment: An Experimental Study of AI in Optimization Research"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05075"
tags: ["GPT-5.6", "优化研究", "判断可靠性"]
---

# Strong at Mathematics, Unreliable at Judgment: An Experimental Study of AI in Optimization Research

用GPT-5.6等在优化研究四类任务上测评，模型能查出18篇论文中17篇的错误，但涉及判断的环节不可靠。

[阅读原文](https://arxiv.org/abs/2612.05075)

## 内容

arXiv:2612.05075v1 Announce Type: cross
Abstract: Optimization researchers report very different experiences with large language models. The goal of this work is to complement these individual experiences with concrete evidence: we examine which research tasks in optimization theory current models can perform reliably, and where human judgment remains essential. We evaluate GPT-5.6, and partly the newer GPT-6.2, on four tasks drawn from published papers across eight areas of optimization -- auditing correctness, simplifying a proof, proving a target result, and choosing what to work on -- using published work as the reference for each. Our key finding is that the model is strong at the mathematical work but unreliable in its own judgments. It found the errors identified in later published corrections in 17 of 18 papers, substantively improved 13 of 22 proofs, and fully proved the stated targets for three of four starting papers. Yet whenever a task required a judgment, such as how serious an error is, whether a rewrite is truly simpler, or which direction is worth pursuing, its assessments could not be trusted. For example, it classified repairable omissions as fatal errors, presented every rewrite as a simplification, and changed its chosen direction when one phrase in the prompt changed. A partial rerun of the error audit with the newer GPT-6.2 showed the same pattern. These results suggest that current models can already carry out much of the mathematical work, while human experts must set the targets and make the final call wherever judgment is required.
