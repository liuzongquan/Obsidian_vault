---
title: "Hierarchical Graph Convolutional Network Approach for Detecting Low-Quality Documents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21350"
tags: ["HGCN", "低质文档", "一致性检测"]
---

# Hierarchical Graph Convolutional Network Approach for Detecting Low-Quality Documents

提出层次图卷积网络检测文档内部不一致与标题正文不符，自建数据集准确率91.20%，公开数据集92.00%。

[阅读原文](https://arxiv.org/abs/2610.21350)

## 内容

arXiv:2610.21350v1 Announce Type: new
Abstract: Consistency within a document is a crucial feature indicative of its quality. Recently, within the vast amount of information produced across various media, there exists a significant number of low-quality documents that either lack internal consistency or contain content utterly unrelated to their headlines. Such low-quality documents induce fatigue in readers and undermine the credibility of the media source that provided them. Consequently, research to automatically detect these low-quality documents based on natural language processing is imperative. In this study, we introduce a hierarchical graph convolutional network (HGCN) that can detect internal inconsistencies within a document and incongruences between the title and body. Moreover, we constructed the Inconsistency Dataset, leveraging published news data and its meta-data, to train our model to detect document inconsistencies. Experimental results demonstrated that the HGCN achieved superior performance with an accuracy of 91.20% on our constructedInconsistency Dataset, outperforming other comparative models. Additionally, on the publicly available incongruent-related dataset, the proposed methodology demonstrated a performance of 92.00%, validating its general applicability. Finally, an ablation study further confirmed the significant impact of meta-data utilization on performance enhancement. We anticipate that our model can be universally applied to detect and filter low-quality documents in the real world.
