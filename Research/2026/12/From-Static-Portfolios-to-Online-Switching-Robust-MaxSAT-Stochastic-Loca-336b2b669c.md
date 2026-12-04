---
title: "From Static Portfolios to Online Switching: Robust MaxSAT Stochastic Local Search with Trajectory-Aware Selection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05946"
tags: ["MaxSAT", "在线算法选择", "局部搜索"]
---

# From Static Portfolios to Online Switching: Robust MaxSAT Stochastic Local Search with Trajectory-Aware Selection

构建MaxSAT随机局部搜索组合与轨迹感知在线选择框架，8个求解器-赛道场景中7个平均分超过最佳单一配置。

[阅读原文](https://arxiv.org/abs/2612.05946)

## 内容

arXiv:2612.05946v1 Announce Type: new
Abstract: Stochastic Local Search (SLS) solvers are among the most popular and effective approaches for MaxSAT. However, their performance can vary substantially across problem instances or throughout an entire search process, such that it is challenging to obtain a single solver to achieve consistently strong performance across heterogeneous problem instances. We present a framework for robust MaxSAT local search based on diverse portfolio construction and trajectory-aware online algorithm selection (OAS). In practice, we construct complementary configuration-solver portfolios that exhibit distinct performance across problem instances. Prediction models have been constructed to estimate the future performance of candidate configurations solely from the search trajectory of solvers, without requiring handcrafted problem-specific features. The resulting framework supports both one-shot algorithm selection (AS) and repeated online algorithm selection while preserving the internal states of solvers throughout the optimization process. We have examined our framework on four SLS solvers, testing on both weighted and unweighted tracks. Experimental results show that at least one of the proposed AS and OAS achieves a higher average score than the best individual portfolio configuration in seven of the eight evaluated solver-track scenarios, and OAS can further improves one-shot warm-start AS. These results demonstrate that online trajectory information provides an effective signal for adapting SLS configurations and improving performance robustness across heterogeneous instances.
