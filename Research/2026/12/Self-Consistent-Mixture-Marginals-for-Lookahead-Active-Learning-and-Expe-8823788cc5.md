---
title: "Self-Consistent Mixture Marginals for Lookahead Active Learning and Experimental Design"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01381"
tags: ["前瞻主动学习", "自洽混合边际", "序贯实验设计"]
---

# Self-Consistent Mixture Marginals for Lookahead Active Learning and Experimental Design

分析前瞻主动学习中参考边际漂移导致采集排序反转，提出无额外重训成本的自洽混合边际打分。

[阅读原文](https://arxiv.org/abs/2612.01381)

## 内容

arXiv:2612.01381v1 Announce Type: cross
Abstract: When reweighting a fixed approximate posterior cannot capture how training will update a model, lookahead active learning methods simulate explicit hypothetical refits. Like nested Monte Carlo (NMC) estimators in Bayesian experimental design, these methods score conditional distributions against a reference marginal. Under exact Bayesian inference, lookahead conditionals average to the pre-update predictive, making it natural to plug in the current model, while NMC commonly estimates the marginal with a separate inner bank of samples. However, when approximate refits break this identity, a separate reference introduces nonnegative marginal drift in expected-KL objectives and a signed offset in entropy-difference objectives that breaks equivalence with expected KL; under finite budgets, an independent marginal bank also splits available posterior draws. We analyze when candidate-varying drift reverses acquisition rankings and evaluate self-consistent mixture scoring, which forms the marginal by averaging the scored conditionals at no extra refit cost. In multi-round targeted image active learning, gene screening, and sequential Bayesian experimental design, this simple change prevents severe entropy-difference failures, recovers the benefit of lookahead refits when drift misaligns with target information, and improves sample efficiency through draw reuse and self-inclusion when budgets are tight. Although self-consistency does not guarantee exact posteriors or universal gains, scoring lookahead conditionals against their own mixture is a straightforward, sound default.
