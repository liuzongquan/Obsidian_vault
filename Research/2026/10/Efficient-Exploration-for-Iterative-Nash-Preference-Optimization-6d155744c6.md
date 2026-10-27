---
title: "Efficient Exploration for Iterative Nash Preference Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.01382"
tags: ["ENPO", "Nash偏好优化", "探索"]
---

# Efficient Exploration for Iterative Nash Preference Optimization

提出探索式Nash偏好优化ENPO，消除标准迭代NLHF对逆KL参数的指数依赖，并在Llama-3-8B上验证。

[阅读原文](https://arxiv.org/abs/2606.01382)

## 内容

arXiv:2606.01382v3 Announce Type: replace-cross
Abstract: Preference alignment is central to improving large language models (LLMs), but reward-based formulations can be restrictive when human preferences are non-transitive. Nash learning from human feedback (NLHF) addresses this limitation by modeling alignment as a preference game and seeking a Nash equilibrium. However, the learning-theoretic foundations of scalable NLHF remain limited: existing regret guarantees rely on explicit preference-model estimation and minimax oracles, whereas simpler iterative methods lack such guarantees. We study online iterative NLHF and identify exploration as a key obstacle. First, we show that standard iterative NLHF can incur an exponential dependence on the inverse KL-regularization parameter, demonstrating that implicit exploration through policy updates can be insufficient. We then propose Exploratory Nash Preference Optimization (ENPO), which combines a SFT-type regularization with adversarial policy exploration. ENPO eliminates this exponential dependence without requiring minimax oracles or explicit preference-model estimation. We further introduce Bonus-Explorer ENPO (BENPO), which uses additional oracles to achieve an $O(\log T)$ regret bound. Finally, we develop Direct ENPO (DENPO), a practical variant of ENPO for fine-tuning LLMs. Experiments with Llama-3-8B-Instruct demonstrate consistent improvements over the evaluated RLHF and NLHF baselines across multiple benchmarks.
