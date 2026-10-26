---
title: "POS-Signature Demonstration Retrieval for In-Context Dependency Parsing"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 71
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31966"
tags: ["POS签名", "示例检索", "依存句法"]
---

# POS-Signature Demonstration Retrieval for In-Context Dependency Parsing

提出按词性签名检索in-context示例用于依存句法分析，标号依附分数优于语义检索1.9-2.7点。

[阅读原文](https://arxiv.org/abs/2610.31966)

## 内容

arXiv:2610.31966v1 Announce Type: new
Abstract: Demonstrations for in-context learning are often retrieved by semantic similarity, which may be a poor proxy for relevance in structured prediction. We study demonstration selection for Universal Dependencies parsing with a POS-signature policy that represents sentences with weighted part-of-speech statistics and retrieves three length-compatible, gold-parsed examples from the labeled training split. We evaluate two open-weight language models without fine-tuning on all 2,077 sentences of the UD English Web Treebank test set, comparing the policy with shot- and format-matched fixed and semantic three-shot baselines, as well as zero-shot, chain-of-thought, and critique-refinement systems. POS-signature retrieval yields the highest labeled attachment score among the tested prompting systems for both models (72.4 and 73.2), outperforming semantic retrieval by 1.9 and 2.7 points; paired-bootstrap 95% confidence intervals exclude zero for both contrasts. Chain-of-thought and refinement comparisons vary across models. These exploratory results favor the tested POS-signature retrieval approach on English-EWT. We release the prompts, archived outputs, and evaluation code.
