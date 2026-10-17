---
title: "ARIA: Runtime Inspection and Amendment for Multi-Agent Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20780"
tags: ["ARIA", "多Agent修复", "运行时干预"]
---

# ARIA: Runtime Inspection and Amendment for Multi-Agent Systems

论文构建含 3953 对执行验证修复的多 Agent 数据集并提出 ARIA 框架，在运行时判断何时如何修复多 Agent 执行。

[阅读原文](https://arxiv.org/abs/2610.20780)

## 内容

arXiv:2610.20780v1 Announce Type: new
Abstract: In LLM-based multi-agent systems (MAS), a local mistake can propagate as other agents build on it, turning a correctable error into a failed task. Diagnosing completed runs or repeatedly re-executing them to search for corrections does not provide a learned policy for intervening while execution is still in progress. We present Agent Runtime Inspection and Amendment (ARIA), a framework for learning when and how to repair ongoing multi-agent executions. Our key intuition is to turn execution-verified repairs into reusable supervision, moving repair search into data construction and training so that a learned model can intervene at runtime without repeatedly testing alternatives. First, we collect over 24{,}000 successful and failed trajectories across four multi-agent frameworks, six benchmarks, and eight host models. From these trajectories, we construct the ARIA dataset, to our knowledge the first large-scale dataset pairing failed multi-agent trajectories with execution-verified repairs. It contains 3{,}953 verified repair pairs, each specifying what went wrong, where to intervene, and how execution should continue. Then, we develop the ARIA framework for MAS-agnostic runtime inspection and amendment, designed to integrate with any MAS that exposes execution trajectories and supports continuation replacement. Using verified repairs as training examples, we teach a compact model to recognize when intervention is needed and how to correct an ongoing run. The aim is to learn repair strategies that apply to related failures in new configurations, rather than merely reproduce individual corrections. Finally, the trained ARIA model demonstrates strong repair performance in both post-hoc and runtime settings, with generalization to unseen frameworks and host models. Our code is available at https://github.com/LabRAI/ARIA.
