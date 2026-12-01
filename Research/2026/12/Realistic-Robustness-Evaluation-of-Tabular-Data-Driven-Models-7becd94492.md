---
title: "Realistic Robustness Evaluation of Tabular Data Driven Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26818"
tags: ["AURORA", "表格鲁棒性", "对抗扰动"]
---

# Realistic Robustness Evaluation of Tabular Data Driven Models

发布开源工具AURORA，统一多种对抗扰动方法评估表格数据分类模型的鲁棒性并可视化脆弱特征。

[阅读原文](https://arxiv.org/abs/2611.26818)

## 内容

arXiv:2611.26818v2 Announce Type: replace-cross
Abstract: The increasing adoption of Machine Learning (ML) models in high-stakes applications has raised critical concerns regarding their robustness against adversarial attacks. While extensive research has focused on adversarial example generation in image and text domains, the study of such examples in tabular data remains comparatively limited, despite its widespread use in real-world systems. This work introduces AURORA, a modular, open-source tool for evaluating the robustness of ML models on tabular data classification. It integrates multiple adversarial perturbation methods and evaluation metrics within a unified framework to systematically assess model behavior under adversarial conditions. Central to AURORA is its evaluation report, which focuses on robustness analysis by quantifying performance degradation, comparing the impact of different perturbation strategies, and identifying model vulnerabilities across features and input regions. The report is complemented by visual artifacts that facilitate the interpretability of robustness patterns. Additionally, AURORA incorporates a distance adjustment mechanism that penalizes implausible adversarial samples based on feature-level constraints, ensuring that the robustness assessment remains grounded in realistic perturbations and is therefore more reliable.
