---
title: "Improving Evaluation Realism with Inference-Time Compute and Deployment Scaffolds"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.02302"
tags: ["评测真实性", "DISH", "对齐评估"]
---

# Improving Evaluation Realism with Inference-Time Compute and Deployment Scaffolds

提出批评精炼与DISH部署仿真测试框架，降低对齐评估中的“评测感知”，效果优于把同等算力用于更多审计。

[阅读原文](https://arxiv.org/abs/2609.02302)

## 内容

arXiv:2609.02302v2 Announce Type: replace
Abstract: A core obstacle to alignment evaluation is evaluation awareness: capable models can tell when they are being tested rather than deployed, weakening the conclusions a safety evaluation can support. We present two techniques that make simulated alignment evaluations harder to distinguish from real deployments. Our first technique, critique refinement, spends additional inference-time compute on each simulator action: the simulator generates multiple candidate actions, refines them using feedback from an instance of the target model on how to make them more realistic, and continues the evaluation with the most deployment-like candidate. Our second technique, DISH (Deployment-Imitating SWE-Agent Harness), wraps the target in an agent harness, reducing the gap between simulated and real deployment environments in coding settings. We test the techniques on multiple target models and find that applying both yields larger realism gains than either alone. We show that automated approaches can improve the realism of alignment evaluations, and that they compare favorably to spending the extra compute on more audit attempts.
