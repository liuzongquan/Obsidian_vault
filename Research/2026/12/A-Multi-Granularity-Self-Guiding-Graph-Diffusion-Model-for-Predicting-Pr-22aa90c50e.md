---
title: "A Multi-Granularity Self-Guiding Graph Diffusion Model for Predicting Private Car Activity"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38768"
tags: ["MAEDE", "私家车活动", "扩散模型"]
---

# A Multi-Granularity Self-Guiding Graph Diffusion Model for Predicting Private Car Activity

提出MAEDE多粒度自引导图扩散模型预测区域私家车活动，RMSE改善超6.8%。

[阅读原文](https://arxiv.org/abs/2611.38768)

## 内容

arXiv:2611.38768v1 Announce Type: new
Abstract: Transportation networks have become a vital component of city infrastructure, with private cars accounting for the largest share of urban transportation. Private car activity reflects individualized travel behaviors, such as Arrive-Stay-Leave (ASL) sequences, which are critical for effective traffic management, parking optimization, and urban planning. In this study, we propose MAEDE (Multi-grAnularity sElf-guiDing Diffusion graph modEl) for probabilistic forecasting of regional private car activity. MAEDE employs a conditional diffusion model as its backbone, leveraging the strengths of diffusion models in probabilistic modeling and their ability to capture complex joint distributions. Additionally, MAEDE incorporates satellite imagery to capture environmental contexts using an LLM-enhanced contrastive learning module. In this module, the LLM generates textual descriptions related to private car activity for each image, and the contrastive learning component aligns these textual and visual representations, effectively encoding critical urban features. To address both long-term trends and short-term fluctuations in private car activity, MAEDE uses a multi-granularity self-guiding mechanism. This mechanism utilizes coarse-grained data at various granularity levels as targets to guide the denoising process, enabling the simultaneous capture of high-level trends and fine-grained details. Extensive experiments on real-world private car trip datasets demonstrate that MAEDE outperforms state-of-the-art baselines, achieving improvements of over 6.8% in Root Mean Squared Error (RMSE) and 14.8% in Continuous Ranked Probability Score (CRPS). Cross-city evaluations further validate MAEDE's robustness and generalization across diverse urban environments. The code of MAEDE is available at: https://github.com/BoLiupro/MAEDE
