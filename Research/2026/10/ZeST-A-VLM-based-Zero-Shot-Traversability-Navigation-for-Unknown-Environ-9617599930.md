---
title: "ZeST: A VLM-based Zero-Shot Traversability Navigation for Unknown Environments"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2508.19131"
tags: ["ZeST", "零样本导航", "VLM不确定性"]
---

# ZeST: A VLM-based Zero-Shot Traversability Navigation for Unknown Environments

提出ZeST，将VLM重复输出融合为不确定性后验，实现零样本可通行导航，成功率90-100%。

[阅读原文](https://arxiv.org/abs/2508.19131)

## 内容

arXiv:2508.19131v4 Announce Type: replace-cross
Abstract: Advances in robotics and autonomous navigation systems hinge on the ability to predict terrain traversability accurately. Traditional methods for generating datasets to train these prediction models often involve putting robots into potentially hazardous environments, posing risks to equipment and safety. To solve this problem, we present ZeST, a novel approach that treats repeated VLM outputs as stochastic measurements and fuses them into an uncertainty-aware posterior. Our approach not only performs zero-shot traversability and mitigates the risks associated with real-world data collection but also accelerates the development of advanced navigation systems, offering a cost-effective and scalable solution. To support our findings, we present navigation results, in both controlled indoor and unstructured outdoor environments. As shown in the experiments, ZeST provides safer navigation with a 90-100% success rate while no baseline exceeds 60%, and keeps complete success under query latencies up to 3.6s.
