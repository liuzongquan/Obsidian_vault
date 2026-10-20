---
title: "MedEvoEval: Evaluating Continual Evolution of Doctor Agents through Simulated Clinical Episodes"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.28900"
tags: ["MedEvoEval", "医生智能体", "临床仿真"]
---

# MedEvoEval: Evaluating Continual Evolution of Doctor Agents through Simulated Clinical Episodes

提出MedEvoEval纵向临床评测框架，基于动作门控的模拟门诊回合，成熟记忆条件在200例上减少0.915轮交互并提升综合效用。

[阅读原文](https://arxiv.org/abs/2606.28900)

## 内容

arXiv:2606.28900v3 Announce Type: replace
Abstract: Doctor agents are moving beyond single-turn answer generation toward evolving clinical decision systems that acquire evidence within episodes and reuse experience across episodes. Fixed-input medical QA and many interactive benchmarks provide limited support for evaluating how episode-level decisions interact with cross-episode experience. We introduce MedEvoEval, an executable longitudinal evaluation framework based on action-gated simulated outpatient episodes. Each case is converted into role-specific patient, examination, and manager views; evidence is revealed through valid actions, and structured traces link observations, actions, final outputs, scores, and optional experience write-back. Experiments show that these traces expose process costs hidden by final-answer scoring, characterize how MDT-style consultation reallocates resources, and support analyses of memory maturation, held-out transfer, update-stage response, and backward retention. On 200 held-out cases, the mature-memory condition with sequential write-back reduces interaction turns by 0.915 and improves composite utility by 0.0483 after Holm correction. MedEvoEval provides a concrete basis for evaluating experience-driven improvement, transfer, and retention. The accompanying artifact provides 700 processed episode records with provenance, role-specific schemas, and execution, scoring, and analysis code.
