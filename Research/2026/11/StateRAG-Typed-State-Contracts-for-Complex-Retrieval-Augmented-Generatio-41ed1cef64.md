---
title: "StateRAG: Typed State Contracts for Complex Retrieval-Augmented Generation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.25379"
tags: ["StateRAG", "检索增强生成", "状态契约"]
---

# StateRAG: Typed State Contracts for Complex Retrieval-Augmented Generation

论文提出StateRAG，用带校验的类型化检索状态协调规划、导航、检索与验证，LongBench Macro F1提升7.7。

[阅读原文](https://arxiv.org/abs/2605.25379)

## 内容

arXiv:2605.25379v4 Announce Type: replace
Abstract: Multi-step retrieval-augmented generation requires tracking evolving information needs, selected evidence, and unresolved gaps. However, free-form trajectories conflate this history, forcing each step to implicitly reconstruct the current state, while existing explicit-state methods remain vulnerable to inconsistent state overwrites. To address these limitations, we introduce StateRAG, a framework that coordinates a Planner, Navigator, Retriever, and Verifier through an explicit retrieval state with checked updates. These roles propose updates across four state fields: the plan, retrieval trace, evidence, and sufficiency assessment. A dedicated controller validates each proposal against the accepted state, rejecting inconsistent updates and guiding revisions within the query budget. A final Reader then answers strictly from the validated evidence. Ablation experiments on a shared graph backend show that StateRAG outperforms free-form trajectory and unverified explicit-state baselines on LongBench by 7.7 and 4.1 Macro F1 points, respectively. These gains consistently extend to document QA and flat passage retrieval. Furthermore, StateRAG surpasses the strongest external baselines by 5.3, 5.0, and 4.3 points on LongBench, QASPER, and DocVQA.
