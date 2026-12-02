---
title: "Sage-Med-Harness: Scaling Medical Agents with a Co-Evolving Component Ecosystem"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02356"
tags: ["Sage-Med-Harness", "医疗智能体", "组件生态"]
---

# Sage-Med-Harness: Scaling Medical Agents with a Co-Evolving Component Ecosystem

提出Sage-Med-Harness按需组装医疗智能体，标准化超1万组件并协同演化；病毒分类Macro-F1达85.8%，PD-L1评分ICC达0.930。

[阅读原文](https://arxiv.org/abs/2612.02356)

## 内容

arXiv:2612.02356v1 Announce Type: new
Abstract: Artificial intelligence (AI) co-scientists and co-clinicians are rapidly advancing across biomedical research and clinical care. However, scaling such agents to diverse medical tasks is hindered by manual harness configuration across domain resources and runtime controls. Here we introduce Sage-Med-Harness, an open framework that builds medical agents on demand by pairing a unified component ecosystem with a co-evolving harness composer. The ecosystem standardizes over 10,000 medical components, combining open-source domain resources with runtime controls extracted from published studies. It audits each component for runnability and safety, and links dependencies, compatibility, and alternatives in a relation graph. For each task, the composer queries this graph to assemble a candidate agent, and an independent evaluator reviews trial runs to guide revisions before verified configurations return to the ecosystem for reuse. We applied Sage-Med-Harness in five case studies spanning cancer target prioritization, clinical trial analysis, viral genomics, clinical diagnosis, and digital pathology. Notably, assembled agents surpassed the per-rank best of 74 nucleotide foundation models across all five viral taxonomic ranks on ViroBench (85.8% versus 76.0% Macro-F1), and reproduced AI-based PD-L1 whole-slide scoring with 0.930 intraclass correlation against pathologist scores. More broadly, Sage-Med-Harness turns community-wide biomedical advances and verified workflows into an open, continually evolving foundation for generalist medical AI.
