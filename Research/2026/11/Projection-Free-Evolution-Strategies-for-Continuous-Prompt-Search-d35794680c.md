---
title: "Projection-Free Evolution Strategies for Continuous Prompt Search"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.13786"
tags: ["连续提示", "进化策略", "免投影"]
---

# Projection-Free Evolution Strategies for Continuous Prompt Search

实证随机投影难捕捉提示空间结构，提出免投影进化策略全空间优化连续提示，GLUE七任务领先。

[阅读原文](https://arxiv.org/abs/2603.13786)

## 内容

arXiv:2603.13786v3 Announce Type: replace
Abstract: Continuous prompt search offers a computationally efficient alternative to conventional parameter tuning in natural language processing tasks. Nevertheless, its practical effectiveness can be significantly hindered by the black-box nature and the inherent high-dimensionality of the objective landscapes. Existing methods typically mitigate these challenges by restricting the search to a randomly projected low-dimensional subspace. However, the effectiveness and underlying motivation of the projection mechanism remain ambiguous. In this paper, we first empirically demonstrate that despite the prompt space possessing a low-dimensional structure, random projections fail to adequately capture this essential structure. Motivated by this finding, we propose a projection-free prompt search method based on evolutionary strategies. By directly optimizing in the full prompt space with an adaptation mechanism calibrated to the intrinsic dimension, our method achieves competitive search capabilities without additional computational overhead. Furthermore, to bridge the generalization gap in few-shot scenarios, we introduce a confidence-based regularization mechanism that systematically enhances the model's confidence in the target verbalizers. Experimental results on seven natural language understanding tasks from the GLUE benchmark demonstrate that our proposed approach significantly outperforms existing baselines.
