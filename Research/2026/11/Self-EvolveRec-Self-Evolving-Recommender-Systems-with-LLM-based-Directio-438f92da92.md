---
title: "Self-EvolveRec: Self-Evolving Recommender Systems with LLM-based Directional Feedback"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.12612"
tags: ["推荐系统进化", "诊断工具", "方向反馈"]
---

# Self-EvolveRec: Self-Evolving Recommender Systems with LLM-based Directional Feedback

用用户模拟器批评与模型诊断构建方向性反馈，让推荐架构自进化，性能优于NAS与LLM代码进化基线。

[阅读原文](https://arxiv.org/abs/2602.12612)

## 内容

arXiv:2602.12612v3 Announce Type: replace-cross
Abstract: Traditional methods for automating recommender system design, such as Neural Architecture Search (NAS), are often constrained by a fixed search space defined by human priors, limiting innovation to pre-defined operators. While recent LLM-driven code evolution frameworks shift fixed search space target to open-ended program spaces, they primarily rely on scalar metrics (e.g., NDCG, Hit Ratio) that fail to provide qualitative insights into model failures or directional guidance for improvement. To address this, we propose Self-EvolveRec, a novel framework that establishes a directional feedback loop by integrating a User Simulator for qualitative critiques and a Model Diagnosis Tool for quantitative internal verification. Furthermore, we introduce a Diagnosis Tool - Model Co-Evolution strategy to ensure that evaluation criteria dynamically adapt as the recommendation architecture evolves. Extensive experiments demonstrate that Self-EvolveRec significantly outperforms state-of-the-art NAS and LLM-driven code evolution baselines in both recommendation performance and user satisfaction. Our code is available at https://github.com/Sein-Kim/self\_evolverec.
