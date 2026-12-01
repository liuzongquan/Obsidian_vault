---
title: "Beyond Structural Realism: Demographic Homophily Calibration in LLM-Generated Social Networks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39265"
tags: ["同质性校准", "社交网络", "LLM生成"]
---

# Beyond Structural Realism: Demographic Homophily Calibration in LLM-Generated Social Networks

研究LLM生成社交网络的人口同质性偏差，比较提示干预、PPO微调和保度重连，PPO后重连可把四类同组比拉近目标。

[阅读原文](https://arxiv.org/abs/2611.39265)

## 内容

arXiv:2611.39265v1 Announce Type: cross
Abstract: Large language models (LLMs) offer a flexible way to generate synthetic social networks when empirical network data are unavailable or difficult to access for network science research. However, existing work shows that while LLMs are capable of forming structurally plausible social ties, they misrepresent demographic homophily, potentially distorting simulations of information diffusion and opinion dynamics. To address this limitation, we study calibration toward reference targets for frequently encountered demographics in social networks, such as gender, race/ethnicity, religion, and political affiliation, while aiming to preserve structural integrity. We introduce three calibration methods, namely prompt intervention, LLM fine-tuning using proximal policy optimization (PPO), and target-aware degree-preserving rewiring. We use Llama-3.1-8B-Instruct (Llama) and Gemma-2-9B-IT (Gemma). PPO improves political and race/ethnicity homophily estimates in both models, with larger reductions in both discrepancies for Llama, whose target homophily discrepancies decrease by 87.4% and 48.8%, respectively. Applying target-aware rewiring to PPO outputs brings all four mean same-group ratios within 0.03 of their targets in both models. Compared with rewiring unmodified model outputs, rewiring PPO outputs required 32.7% fewer swaps for Llama and 17.5% fewer swaps for Gemma while retaining more original ties in both models.
