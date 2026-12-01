---
title: "When Style Similarity Scores Fail: Diagnosing Raw CSD Cosine in Artist-Style Evaluation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.09030"
tags: ["CSD", "风格相似度", "评估诊断"]
---

# When Style Similarity Scores Fail: Diagnosing Raw CSD Cosine in Artist-Style Evaluation

提出判别差距诊断指标，发现CSD余弦风格相似度在89位艺术家中20位失效，并给出CSD+读出改进。

[阅读原文](https://arxiv.org/abs/2605.09030)

## 内容

arXiv:2605.09030v3 Announce Type: replace
Abstract: The cosine similarity of the Contrastive Style Descriptor (CSD) is widely used as a style score in text-to-image evaluation, and it is usually averaged over several artists. This presupposes that a high value is evidence for the style of the artist in question. We introduce the discrimination gap, a diagnostic that tests a necessary condition for this on the evaluation corpus itself: the works of an artist have to be more similar to each other than to the works of any other artist. On an audited corpus of works in the public domain the condition fails for 20 of 89 artists, and two large public corpora show comparable rates at the same number of artists and works. We separate three causes. Local density can be corrected by a different readout of the same embeddings, cross-domain similarity local scaling (CSLS), the influence of the technique can be avoided by the choice of the reference works, and the overlap between artists of one tradition remains on all four encoders that we tested. If the readout is combined with a larger input, for which the positional embeddings of the encoder are interpolated, the area under the ROC curve of pair verification rises from 0.891 to 0.911. We call the protocol of this readout and the optional larger input CSD+. It works on the frozen encoder and is not a new encoder. A verification test on unseen artists and two tests with generated images support the diagnosis. In the larger one, which uses four text-to-image models, the intended artist is ranked first in 88 of 95 cases if the gap is positive and in 1 of 92 cases if it is negative. The diagnostic should therefore be run before cosine values are averaged over artists.
