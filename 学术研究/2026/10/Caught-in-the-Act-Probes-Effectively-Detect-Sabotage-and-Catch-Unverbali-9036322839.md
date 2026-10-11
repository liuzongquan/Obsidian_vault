---
title: "Caught in the Act: Probes Effectively Detect Sabotage and Catch Unverbalized Deception"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 85
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12445"
tags: ["欺骗检测", "探针", "FIBS"]
---

# Caught in the Act: Probes Effectively Detect Sabotage and Catch Unverbalized Deception

训练探针检测LLM智能体欺骗与破坏，在SHADE-Arena达98.8% AUC，并发布FIBS数据集。

[阅读原文](https://arxiv.org/abs/2610.12445)

## 内容

arXiv:2610.12445v1 Announce Type: cross
Abstract: Recent incidents have highlighted the challenge of monitoring LLM agents and the danger of models deceiving people. We show that white-box deception detection via probes can be scaled up to frontier monitoring settings by collecting the largest deception dataset to date for training probes and introducing a novel probe architecture which can aggregate information across many layers and tokens. Our probes achieve 98.8% AUC in SHADE-Arena, surpassing an Opus 5.5 text-monitoring baseline, and show improved efficacy as the underlying model is scaled up. To push our probes to their limit, we test them on several cases where deception cannot be determined from the context alone. In these cases, which we refer to as introspective deception, the ground truth can only be determined through careful elicitation or thorough knowledge of a model's training data. In one such evaluation, we show that probes can distinguish transcripts containing a model's true hidden goal from other goals with an AUC of up to 99.7%. Our probes also readily detect deception on prominent open-weight models which lie about politically sensitive topics, and about their beliefs when put under pressure. We release our training dataset, dubbed FIBS, to help drive frontier deployment of effective probes, and encourage the community to expand upon it with further examples of deception and sabotage.
