---
title: "The First-Order Value of Free Covariates in Budgeted Risk Monitoring"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00576"
tags: ["风险监控", "标签预算", "协变量触发"]
---

# The First-Order Value of Free Covariates in Budgeted Risk Monitoring

研究利用免费协变量触发标签请求的风险监控，证明可节省至少1/b轮检测延迟，并分析良性输入偏移代价。

[阅读原文](https://arxiv.org/abs/2611.00576)

## 内容

arXiv:2611.00576v1 Announce Type: cross
Abstract: A deployed model sees its inputs for free, but checking whether its risk has risen requires costly labels. We study how to spend a label budget so that a risk increase is detected quickly while false alarms stay controlled, including under input shifts that keep the risk below a safety threshold $\tau$. Let $A$ be the false-alarm control scale and $h(r)=\mathrm{kl}(r,\tau)$ the Bernoulli KL divergence between the changed risk $r$ and $\tau$. At label rate $b=c/\log A$, we prove that every rule that chooses requests from its own label history has worst-case (Lorden) delay at least $(1/h(r)+1/c)\log A$ to first order: besides collecting evidence, it must wait for its next label. The bound needs only a label budget on one finite stretch of safe source data and false-alarm control over an initial window; a bound on the average time to false alarm does not suffice. When a harmful change also shifts the inputs, a rule that lets the inputs trigger labeling attains delay $\log A/h(r)$ to first order on a fixed Gaussian model, so free covariates save at least $1/b$ rounds. A hybrid rule adds a label-history fallback for risk changes that leave the inputs unchanged. Synthetic experiments and two ACS tasks, with strengthened label-only baselines, show the predicted pattern. The covariate trigger has a cost: because its budget is calibrated on the source, a benign input shift can make it request nearly every label.
