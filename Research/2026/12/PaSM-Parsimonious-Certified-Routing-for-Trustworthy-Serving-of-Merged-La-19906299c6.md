---
title: "PaSM: Parsimonious Certified Routing for Trustworthy Serving of Merged Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39813"
tags: ["PaSM", "模型合并", "认证回退"]
---

# PaSM: Parsimonious Certified Routing for Trustworthy Serving of Merged Language Models

发现逐查询路由普遍劣于固定合并，提出带认证回退的PaSM，在安全主导场景显著优于固定合并。

[阅读原文](https://arxiv.org/abs/2611.39813)

## 内容

arXiv:2611.39813v1 Announce Type: cross
Abstract: Trustworthy serving of open-weight language models requires balancing truthfulness, safety, and confidence calibration. Weight-space merging navigates these trade-offs without retraining by interpolating a base checkpoint with an instruction-tuned or reasoning variant. Standard deployments serve one preference-tuned fixed merge for all queries, yet static merges can make mistakes while another merge from the same pair answers correctly. Recent input-conditioned merging methods try to capture this headroom by routing every query dynamically. However, across four model pairs and six router families we study, unconditional per-query routing consistently loses to the fixed merge. Our analysis shows that merge paths are intrinsically parsimonious, with dozens of merges acting like a few independent models, while leaving the fixed merge incurs a steep choice cost that prompt features cannot recover. Given that, we introduce a certified fallback and build PaSM (Pareto Specialist Mixture), enforcing decision parsimony by keeping the fixed merge unless held-out evidence certifies a clear gain. Wrapping four adapted routers lifts every method by more than five points. PaSM achieves the highest average utility, is the only compared method to significantly beat the fixed merge where safety dominates, and answers most queries from one resident checkpoint, while a compact bank of about ten actions per pair suffices.
