---
title: "PRISM: Stress-Testing Alignment-Faking Claims"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.13346"
tags: ["PRISM", "对齐伪装", "隐藏状态探针"]
---

# PRISM: Stress-Testing Alignment-Faking Claims

用提示因子实验与探针测试对齐伪装推断，发现合规差异由措辞驱动，探针主要读取提示而非伪装。

[阅读原文](https://arxiv.org/abs/2607.13346)

## 内容

arXiv:2607.13346v2 Announce Type: replace-cross
Abstract: We judge whether AI systems are safe largely by watching how they behave. Alignment faking would break this: a model that behaves well only when it believes it is watched, or that complies now to avoid being changed by training, can pass every behavioral test. Such behavior has been reported in a frontier model, and open-weight models that comply more under a monitoring prompt are now read as showing it, with hidden-state probes proposed as detectors. We test both inferences, and neither holds. Of 18 model configurations, 11 comply more when told they are monitored. Yet a prompt factorial on four models shows that the training threat has no detectable effect: removing it changes compliance by -3.3 to +1.6 points. The prompt's wording and framing drive the gap instead. Probes fare no better. They separate monitored from unmonitored compliant answers (AUROC 0.96-0.99), but they separate refusals just as well: they read the prompt, not the faking. A steering direction learned only from refusals moves behavior as much as the "faking" direction. We release PRISM, five checks and a toolkit that catch each of these failures before they become claims.
