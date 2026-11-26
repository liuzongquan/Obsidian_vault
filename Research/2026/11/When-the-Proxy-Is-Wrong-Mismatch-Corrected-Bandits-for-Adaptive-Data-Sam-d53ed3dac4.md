---
title: "When the Proxy Is Wrong: Mismatch-Corrected Bandits for Adaptive Data Sampling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34707"
tags: ["数据采样", "多保真老虎机", "代理失配"]
---

# When the Proxy Is Wrong: Mismatch-Corrected Bandits for Adaptive Data Sampling

把代理模型失配建模为多保真老虎机，CivilComments-WILDS最差组准确率提升6.3-10.5点。

[阅读原文](https://arxiv.org/abs/2611.34707)

## 内容

arXiv:2611.34707v1 Announce Type: cross
Abstract: Data allocation methods often use a small proxy model to select training data for a larger target model. However, this proxy can rank data differently from the target, leading to suboptimal training performance. To address this problem, we model the mismatch between the proxy and target models and incorporate it into the allocation decision. To do so, the problem is cast as a multi-fidelity bandit, where each arm is a data intervention. The proxy reward is observed every round, whereas the target reward is revealed only on rare audits of the same update. These paired observations identify arm-wise mismatches without assuming a shared offset or preservation of rankings. Mismatch-corrected bandits correct the proxy with paired residuals, audit only uncertain decisions, and pace the audit budget over training. From a theoretical viewpoint, we prove a regret decomposition and lower bounds under stationarity. These bounds show that proxy-only allocation can incur linear regret and that a minimum number of paired audits is necessary. Under abrupt changes, using the audit budget early can also incur linear regret. A sliding-window policy that spreads audits over training achieves regret of order $\sqrt{\Gamma\_T T\log T}$ where $\Gamma\_T$ denotes the number of change points. Experimentally, we test the approach in a closed-loop proof of concept on CivilComments-WILDS, where BERT-Small guides the training of BERT-Large. Mismatch correction improves worst-group accuracy over a target-only policy with the same target-model budget. Spreading audits over training improves worst-group accuracy by 6.3 to 10.5 percentage points at the same audit count.
