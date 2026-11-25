---
title: "Patient-Zero: Scaling Synthetic Patient Agents to Real-World Distributions without Real Patient Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2509.11078"
tags: ["Patient-Zero", "合成患者", "医疗智能体"]
---

# Patient-Zero: Scaling Synthetic Patient Agents to Real-World Distributions without Real Patient Data

提出无需真实病历的合成患者框架，结合分层合成与双轨记忆，下游MedQA和MMLU分别提升24.0%和14.5%。

[阅读原文](https://arxiv.org/abs/2509.11078)

## 内容

arXiv:2509.11078v3 Announce Type: replace
Abstract: Synthetic data generation with Large Language Models (LLMs) has emerged as a promising solution in the medical domain to mitigate data scarcity and privacy constraints. However, existing approaches remain constrained by their derivative nature, relying on real-world records, which pose privacy risks and distribution biases. Furthermore, current patient agents face the Stability-Plasticity Dilemma, struggling to maintain clinical consistency during dynamic inquiries. To address these challenges, we introduce Patient-Zero, a novel framework for ab initio patient simulation that requires no real medical records. Our Medically-Aligned Hierarchical Synthesis framework generates comprehensive and diverse patient records from medical knowledge via stratified attribute permutation. To support rigorous clinical interaction, we design a Dual-Track Cognitive Memory System to enable agents dynamically update memory while preserving logical consistency and persona adherence. Extensive evaluations show that Patient-Zero outperforms baselines in both data quality and interaction fidelity. In physician evaluations, our records obtain the highest mean diversity, consistency, and completeness ratings. Downstream medical reasoning model trained on our synthetic dataset shows substantial performance gains (MedQA +24.0%; MMLU +14.5%), demonstrating the practical utility of our framework.
