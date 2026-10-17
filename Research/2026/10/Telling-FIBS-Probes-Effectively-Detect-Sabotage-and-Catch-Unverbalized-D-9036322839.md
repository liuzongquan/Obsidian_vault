---
title: "Telling FIBS: Probes Effectively Detect Sabotage and Catch Unverbalized Deception"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12445"
tags: ["FIBS", "欺骗检测", "探针"]
---

# Telling FIBS: Probes Effectively Detect Sabotage and Catch Unverbalized Deception

构建迄今最大欺骗数据集FIBS并提出跨层探针，在SHADE-Arena达98.3% AUROC。

[阅读原文](https://arxiv.org/abs/2610.12445)

## 内容

arXiv:2610.12445v3 Announce Type: replace-cross
Abstract: Recent incidents have highlighted the challenge of monitoring LLM agents and the danger of models deceiving people. We show that white-box deception detection via probes can be scaled up to frontier monitoring settings by collecting the largest deception dataset to date for training probes and introducing a novel probe architecture which can aggregate information across many layers and tokens. Our probes surpass black-box monitors on agentic coding benchmarks, achieving 98.3% AUROC in SHADE-Arena and 98.0% in BashArena (vs. 97.7%, 97.6% resp. for action-only text monitors), and show improved efficacy as the underlying model is scaled up. We further test probes on several cases where deception cannot be determined from the context alone; in these cases of introspective deception, the ground truth can only be determined through careful elicitation or knowledge of a model's training data. In one such evaluation, we show that probes can distinguish transcripts containing a model's true hidden goal from other goals with an AUROC of up to 99.7%. Our probes also detect deception on prominent open-weight models which lie about politically sensitive topics when put under pressure. We release our training dataset, dubbed FIBS, to help drive frontier deployment of effective probes, and encourage the community to expand upon it with further examples of deception and sabotage.
