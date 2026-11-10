---
title: "Graph learning-assisted logic-based Benders decomposition for distributionally robust in-station train rescheduling under disruptions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.07520"
tags: ["GNN-LBBD", "列车调度", "Benders分解"]
---

# Graph learning-assisted logic-based Benders decomposition for distributionally robust in-station train rescheduling under disruptions

GNN-LBBD用图神经网络引导逻辑Benders分解，求解扰动下列车重调度，总延误降低约17%。

[阅读原文](https://arxiv.org/abs/2611.07520)

## 内容

arXiv:2611.07520v2 Announce Type: replace
Abstract: Resource closures, arrival delays, and processing-time extensions jointly alter station operations during disruptions. Uncertain reopening times further complicate decisions about holding trains and selecting alternative routes. We use observations of disruption-resolution stages to update conditional predictions of the remaining closure duration. A distributionally robust model accounts for errors in scenario probability estimates and jointly optimizes train routes, sequences, and timings. Logic-based Benders decomposition coordinates routing and resource scheduling. Conditional cuts exploit resource-use patterns, and a graph neural network guides the solution order of resource relaxations. Together, these components form the GNN-LBBD algorithm. Across 28 test instances for a five-track station, GNN-LBBD achieved a mean total completion delay of 61.13 train-min. This was 16.63% lower than tabu search and 20.06% lower than variable neighborhood search. Its mean total computation time was close to that of tabu search. On six representative instances, using stage observations reduced mean total completion delay by approximately 21.7%. Continued updating of reopening-time predictions allows route and entry-time adjustments during closures, reducing delays caused by waiting for reopening.
