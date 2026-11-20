---
title: "Sample-efficient end-to-end Optical Music Recognition through Active Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25975"
tags: ["光学乐谱识别", "主动学习", "低资源标注"]
---

# Sample-efficient end-to-end Optical Music Recognition through Active Learning

将主动学习引入端到端光学乐谱识别，比较不确定性与多样性采样在低标注预算下的效果。

[阅读原文](https://arxiv.org/abs/2611.25975)

## 内容

arXiv:2611.25975v1 Announce Type: new
Abstract: End-to-end approaches to Optical Music Recognition (OMR) have recently shown promising results, but their performance often degrades on unseen data. A common solution is to pretrain and fine-tune models with annotated samples from the target domain, improving adaptation to new distributions. However, this process typically requires extensive manual annotation to yield competitive models, making it costly and time-consuming. In this work, we explore Active Learning to reduce this burden by selecting informative samples for labeling in low-resource scenarios, where the amount of manual annotation that can be performed is limited. We evaluate both uncertainty- and diversity-based sampling strategies on staff-level and full-page corpora. Results show that confidence-based sampling performs comparably to oracle selection (based on true error), and that each scenario benefits from a tailored strategy.
