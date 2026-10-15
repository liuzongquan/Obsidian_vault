---
title: "EvoQuantLab: Training-Free Dual-Loop Evolution for Auditable Quantitative Research"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17130"
tags: ["EvoQuantLab", "因子挖掘", "双环进化"]
---

# EvoQuantLab: Training-Free Dual-Loop Evolution for Auditable Quantitative Research

提出免训练双环自进化因子发现框架EvoQuantLab，在CSI 500与S&P 500日频年化收益18.34%和21.30%。

[阅读原文](https://arxiv.org/abs/2610.17130)

## 内容

arXiv:2610.17130v2 Announce Type: new
Abstract: Automated alpha factor discovery is critical for modern quantitative research. While large language models (LLMs) have increasingly been integrated into quantitative workflows, existing agent-based approaches remain highly susceptible to severe backtest overfitting. To address this challenge, we propose EvoQuantLab, a training-free, dual-loop self-evolving framework for robust factor discovery. Instead of relying entirely on LLM generation, EvoQuantLab deploys an inner genetic-programming (GP) loop that dramatically improves token efficiency while evolving typed factor expressions under structural and diversity constraints. An outer diagnosis loop then systematically audits evidence across cycles to drive protocol-level improvements. Furthermore, our evaluation pipeline applies multi-metric validation to rigorously filter out spurious factors before deployment. Extensive out-of-sample experiments across both daily and hourly frequencies -- covering equities and cryptocurrency -- demonstrate the robustness of EvoQuantLab. Specifically, on daily CSI 500 and S&P 500 tasks, EvoQuantLab achieves leading annualized returns of 18.34% and 21.30%, consistently outperforming existing agent baselines. On high-turnover hourly cryptocurrency data, EvoQuantLab delivers a 37.91% annualized return while effectively avoiding execution collapse.
