---
title: "Representation Alignment from a Few Paired Data via Distilled Optimal Transport"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12781"
tags: ["最优传输", "表示对齐", "少样本配对"]
---

# Representation Alignment from a Few Paired Data via Distilled Optimal Transport

研究仅100至500对配对数据下的双模态表示对齐，用配对锚点构建公共坐标并做熵正则最优传输蒸馏到轻量编码器，在Flickr30k、MS-COCO等超越同预算方法。

[阅读原文](https://arxiv.org/abs/2610.12781)

## 内容

arXiv:2610.12781v1 Announce Type: new
Abstract: Aligning two independently pretrained unimodal encoders typically demands millions of paired examples. In this paper, we study the regime where only $N \sim 100$--$500$ pairs are available, while unpaired data on either side is abundant. Our method expresses every representation by its similarities to the $N$ paired anchors, which places both modalities in a common coordinate system; matches the two point clouds with a single entropic optimal transport problem solved over the entire pool, whose marginal constraints counteract the hubness that defeats nearest-neighbor matching; and distills the resulting plan into two lightweight encoders, so that the correspondence becomes inductive. We additionally put this marginal constraint in relation with the one-step hub corrections of the bilingual lexicon induction literature. Pairing is required only for the anchors: the unpaired collections may be drawn independently from the two marginals, so that no item outside the anchor set needs to have both of its modalities observed. We evaluate on image-text and molecule-text alignment, where our method outperforms existing approaches at the same anchor budget on Flickr30k, MS-COCO and ChEBI-20.
