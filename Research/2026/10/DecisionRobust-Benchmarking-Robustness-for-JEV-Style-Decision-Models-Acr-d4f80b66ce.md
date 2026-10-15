---
title: "DecisionRobust: Benchmarking Robustness for JEV Style Decision Models Across Text and Vision"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19118"
tags: ["DecisionRobust", "JEV决策模型", "鲁棒性基准"]
---

# DecisionRobust: Benchmarking Robustness for JEV Style Decision Models Across Text and Vision

提出DecisionRobust基准，跨文本与视觉评测决策模型鲁棒性，覆盖多种攻击，发现对输入扰动的抵抗力不必然意味着抗提示注入。

[阅读原文](https://arxiv.org/abs/2610.19118)

## 内容

arXiv:2610.19118v1 Announce Type: new
Abstract: Emerging decision models such as JEV provide typed interfaces that map task instructions and observations directly to choices, judgments, and scores. As these models are increasingly used for automated decision-making, understanding their reliability under adversarial manipulation becomes critical. We introduce DecisionRobust, a benchmark for systematically evaluating the robustness of decision models across textual and visual inputs. Our benchmark covers practical decision-making scenarios and a diverse suite of attacks, including semantics-preserving text perturbations, image perturbations, and prompt injection in both modalities. We curate evaluation sets through external validity checks and cross-model candidate selection. We evaluate 30 model configurations on text tasks and 17 on vision tasks, including 24 and 12 held-out models, respectively, that are excluded from candidate selection. Our experiments reveal several key findings. First, attacks expose vulnerabilities beyond the models used for construction and selection, although optimized image perturbations transfer weakly to many targets even with multiple surrogates. Second, relative model robustness varies across tasks and attack types, and resistance to input perturbations does not necessarily imply resistance to prompt injection. Third, label-consistency checks substantially reduce measured attack success across text and image settings, highlighting the importance of validating apparent failures. The benchmark is available at https://yifan-lan.github.io/DecisionRobust/.
