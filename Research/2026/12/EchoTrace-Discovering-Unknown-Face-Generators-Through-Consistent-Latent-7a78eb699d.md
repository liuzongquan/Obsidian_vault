---
title: "EchoTrace: Discovering Unknown Face Generators Through Consistent Latent Traces"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38885"
tags: ["EchoTrace", "生成器溯源", "人脸伪造"]
---

# EchoTrace: Discovering Unknown Face Generators Through Consistent Latent Traces

提出无标签开放世界人脸生成器归因方法，在两组各十种生成器上ARI约为最强方法两倍并估出源数量。

[阅读原文](https://arxiv.org/abs/2611.38885)

## 内容

arXiv:2611.38885v1 Announce Type: new
Abstract: Forensic analysis of AI-generated images increasingly requires knowing which generator produced an image, not only whether it is synthetic. In practice, collections of synthetic images come with no labels, may include unseen generators, and contain an unknown number of sources. We address this label-free open-world source attribution problem: partitioning an unlabeled set of generated images by source generator, with the number of generators unknown. We focus on synthetic faces, the main vector of fake profiles and impersonation, where generators must be told apart by their trace rather than by what they depict. We propose EchoTrace, which isolates generator traces as the residuals of a masked local predictor in the latent space of a frozen autoencoder. It embeds them with a self-supervised encoder, adapts the representation transductively to the unlabeled collection through mutual neighbors and label-free pseudo-classes, and estimates the number of sources from a catalog of identities that recur in the collection. No source label is used for training, model selection, or stopping. On two datasets of ten face generators each, EchoTrace roughly doubles the adjusted Rand index of the strongest label-free method and estimates the number of generators to within about one on average, also when all generators share the same resolution, where prior label-free methods collapse to a few clusters. Code will be released upon acceptance.
