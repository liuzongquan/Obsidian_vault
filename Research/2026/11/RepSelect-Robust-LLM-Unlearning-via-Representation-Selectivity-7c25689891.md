---
title: "RepSelect: Robust LLM Unlearning via Representation Selectivity"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.17168"
tags: ["RepSelect", "机器遗忘", "表征选择性"]
---

# RepSelect: Robust LLM Unlearning via Representation Selectivity

提出RepSelect遗忘方法，在每次更新前塌缩权重梯度主成分以隔离遗忘集表征，重学后答案概率下降幅度为基线4至40倍。

[阅读原文](https://arxiv.org/abs/2606.17168)

## 内容

arXiv:2606.17168v4 Announce Type: replace
Abstract: When LLM weights are open or fine-tuning is available through an API, suppressing hazardous knowledge and tendencies is not enough: removal has to be deep enough that an adversary cannot restore it. Existing unlearning is shallow by this standard: fine-tuning or a handful of in-context examples brings the behaviour back, and it often degrades general capabilities in the process. We identify a root cause: existing methods edit representations shared with the retain set and lying in the subspace that a fine-tuning attacker recovers, making unlearning simultaneously easy to undo and disruptive. Leveraging this, we propose RepSelect (Representation Selectivity), which isolates forget-set-specific representations by collapsing the top principal components of the weight gradients before each unlearning update, preserving general capabilities while limiting what fine-tuning can recover. Across five unlearning datasets spanning both knowledge (biohazard, cyber, facts about real individuals) and tendencies (abusive, sycophantic), and three model families covering dense and Mixture-of-Experts architectures, RepSelect yields a 4-40x larger drop in post-relearning answer probability than five widely used baselines (GradDiff, NPO, SimNPO, RMU, UNDIAL). It is also near-perfectly robust to few-shot prompting. Our results show that unlearning needs to be selective about which representations it edits.
