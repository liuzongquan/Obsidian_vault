---
title: "Behavioral Forgetting Is Not Privacy in Machine Unlearning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21799"
tags: ["机器遗忘", "跨语言查询", "隐私"]
---

# Behavioral Forgetting Is Not Privacy in Machine Unlearning

论证行为层面的遗忘不等于隐私，跨语言查询实验显示多语模型遗忘效果随语言与书写系统显著变化。

[阅读原文](https://arxiv.org/abs/2610.21799)

## 内容

arXiv:2610.21799v1 Announce Type: new
Abstract: Machine unlearning aims to remove targeted information from large language models, but existing evaluations often measure forgetting only on a designated benchmark distribution. We argue that such behavioral forgetting is an insufficient standard for privacy-oriented unlearning, and that evaluation should instead test whether forgetting persists across the access paths through which the same information may be recovered. We demonstrate this with a controlled case study of cross-lingual querying: across multiple multilingual model families, forgetting varies substantially when semantically equivalent information is queried in different languages and scripts. A single access path is therefore enough to expose a real gap between behavioral forgetting and information inaccessibility, motivating broader evaluation of access-path generalization and adversarial recoverability alongside in-distribution forgetting.
