---
title: "Meta-RL with Bayesian Linear Task Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.20974"
tags: ["GLiBRL", "贝叶斯元RL", "共轭推断"]
---

# Meta-RL with Bayesian Linear Task Models

提出GLiBRL用广义线性任务模型与共轭贝叶斯推断替代变分近似，元强化学习零样本测试性能领先。

[阅读原文](https://arxiv.org/abs/2512.20974)

## 内容

arXiv:2512.20974v5 Announce Type: replace-cross
Abstract: Deep Bayesian reinforcement learning adapts to unseen tasks by inferring latent transition and reward models, but existing methods typically rely on variational posteriors and evidence lower bounds, introducing approximation error and unstable task representations. We introduce GLiBRL, a deep Bayesian RL framework that combines generalised linear task models with learnable non-linear basis functions. GLiBRL features conjugate Bayesian inference, yielding exact, sequential posterior updates over task parameters and model noise, together with a closed-form marginal likelihood that eliminates variational inference. The update is naturally permutation-invariant, allowing GLiBRL to integrate with both off- and on-policy algorithms. GLiBRL also learns task representation admitting an exact kernel identity, relating distances between task representations to kernel discrepancies over the task contexts. Compared against eight representative or recent meta reinforcement learning methods, GLiBRL achieves the highest aggregate zero-shot test performance on both the MuJoCo locomotion and MetaWorld manipulation benchmarks.
