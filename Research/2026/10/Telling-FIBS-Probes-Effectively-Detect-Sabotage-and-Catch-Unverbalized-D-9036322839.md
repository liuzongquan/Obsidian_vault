---
title: "Telling FIBS: Probes Effectively Detect Sabotage and Catch Unverbalized Deception"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12445"
tags: ["FIBS", "欺骗检测探针", "SHADE-Arena"]
---

# Telling FIBS: Probes Effectively Detect Sabotage and Catch Unverbalized Deception

提出FIBS数据集与跨层跨token探针架构，白盒检测LLM欺骗在SHADE-Arena达98.4% AUROC。

[阅读原文](https://arxiv.org/abs/2610.12445)

## 内容

arXiv:2610.12445v2 Announce Type: replace-cross
Abstract: Recent incidents have highlighted the challenge of monitoring LLM agents and the danger of models deceiving people. We show that white-box deception detection via probes can be scaled up to frontier monitoring settings by collecting the largest deception dataset to date for training probes and introducing a novel probe architecture which can aggregate information across many layers and tokens. Our probes achieve 98.4\% AUROC in SHADE-Arena and 98.0\% in BASH-Arena (vs. 97.9\%, 97.6\% resp. for action-only text monitors) and show improved efficacy as the underlying model is scaled up. We further test probes on several cases where deception cannot be determined from the context alone. In these cases, which we refer to as introspective deception, the ground truth can only be determined through careful elicitation or thorough knowledge of a model's training data. In one such evaluation, we show that probes can distinguish transcripts containing a model's true hidden goal from other goals with an AUROC of up to 99.7\%. Our probes also readily detect deception on prominent open-weight models which lie about politically sensitive topics, and about their beliefs when put under pressure. We release our training dataset, dubbed \fibs, to help drive frontier deployment of effective probes, and encourage the community to expand upon it with further examples of deception and sabotage.
