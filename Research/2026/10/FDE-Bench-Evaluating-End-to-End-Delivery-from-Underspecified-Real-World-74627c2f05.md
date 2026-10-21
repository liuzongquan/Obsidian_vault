---
title: "FDE-Bench: Evaluating End-to-End Delivery from Underspecified Real-World Business Requests"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14539"
tags: ["FDE-Bench", "需求澄清", "端到端交付"]
---

# FDE-Bench: Evaluating End-to-End Delivery from Underspecified Real-World Business Requests

论文提出基于真实客户项目的 FDE-Bench，评估 Agent 在需求欠明确时通过对话澄清并迭代优化完成交付，最佳配置交付分仅 0.551。

[阅读原文](https://arxiv.org/abs/2610.14539)

## 内容

arXiv:2610.14539v3 Announce Type: replace
Abstract: Real-world business requests often leave key requirements unstated because frontline practitioners struggle to articulate rules they know from experience. Forward-deployed engineers (FDEs) must elicit these requirements through dialogue and iteratively optimize solutions until they meet customer acceptance criteria. Existing optimization benchmarks typically start from explicit objectives, while clarification benchmarks often introduce information gaps into existing tasks. We introduce FDE-Bench, the first benchmark built from real customer projects to evaluate agents on end-to-end delivery tasks that require interactive requirement clarification and iterative optimization. Its 49 cases span combinatorial optimization and machine learning. Clarification targets are distilled from discussions between frontline practitioners and FDEs. Agents elicit missing requirements from a simulated customer, and case-specific evaluators assess final artifacts against acceptance criteria using customer-accepted FDE solutions as quality references. Across 18 agent configurations, the highest mean delivery score is only 0.5510, compared with an FDE reference of 1.0. The highest delivery success rate (DSR), defined as the fraction of planned runs reaching this reference, is only 6.12%. These results show that reliable FDE-level end-to-end delivery remains out of reach for the evaluated agents on underspecified real-world business tasks. The benchmark project page is available at https://baidubce.github.io/FM-Agent/FDE-Bench/.
