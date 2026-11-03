---
title: "Measuring Affinity between Attention-Head Weight Subspaces via the Projection Kernel"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.10266"
tags: ["投影核", "注意力头", "子空间相似度"]
---

# Measuring Affinity between Attention-Head Weight Subspaces via the Projection Kernel

用投影核度量注意力头权重子空间相似度，在IOI任务上比组合分数更清晰。

[阅读原文](https://arxiv.org/abs/2601.10266)

## 内容

arXiv:2601.10266v2 Announce Type: replace
Abstract: Understanding relationships between attention heads is essential for interpreting the internal structure of Transformers, yet existing metrics do not capture this structure well. We focus on the subspaces spanned by attention-head weight matrices and quantify head-to-head relationships using the Projection Kernel (PK), a principal-angle-based measure of subspace similarity. Experiments on GPT2-small, BLOOM-560M, and Qwen2-0.5B-Instruct show that PK reproduces known head-to-head interactions on the IOI task more clearly than prior metrics such as the Composition Score. We further introduce a framework to quantify the informativeness of PK distributions by comparing them with a reference distribution derived from random orthogonal subspaces. As an application, we analyze a directed graph constructed from PK and show that, in GPT2-small, L4H7 acts as a hub by functioning as an Identity Head.
