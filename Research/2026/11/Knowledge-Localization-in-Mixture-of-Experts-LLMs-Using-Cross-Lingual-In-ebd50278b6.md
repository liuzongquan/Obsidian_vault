---
title: "Knowledge Localization in Mixture-of-Experts LLMs Using Cross-Lingual Inconsistency"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.17102"
tags: ["MoE知识定位", "跨语言不一致", "专家路由"]
---

# Knowledge Localization in Mixture-of-Experts LLMs Using Cross-Lingual Inconsistency

利用跨语言不一致定位MoE大模型中的知识专家，仅停用约20个专家（共6000）即导致超40%问题答错。

[阅读原文](https://arxiv.org/abs/2603.17102)

## 内容

arXiv:2603.17102v3 Announce Type: replace-cross
Abstract: Modern LLMs continue to exhibit significant variance in behavior across languages, such as being able to recall factual information in some languages but not others. While typically studied as a problem to be mitigated, in this work, we propose leveraging this cross-lingual inconsistency as a tool for interpretability in mixture-of-experts (MoE) LLMs. Our knowledge localization framework contrasts routing for sets of languages where the model correctly recalls information from languages where it fails. This allows us to isolate model components that play a functional role in answering about a piece of knowledge. Our method proceeds in two stages: (1) querying the model with difficult factual questions across a diverse set of languages to generate "success" and "failure" activation buckets and then (2) applying a statistical contrastive analysis to the MoE router logits to identify experts important for knowledge. To validate the necessity of this small number of experts for answering a knowledge question, we deactivate them and re-ask the question. We find that despite only deactivating about 20 out of 6000 experts, the model no longer answers correctly in over 40% of cases. Generally, this method provides a realistic and scalable knowledge localization approach to address increasingly complex LLMs.
