---
title: "Concept Bottleneck Models in the Wild: Assessing Interpretability under Image Corruptions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40767"
tags: ["概念瓶颈", "图像腐蚀", "可解释性"]
---

# Concept Bottleneck Models in the Wild: Assessing Interpretability under Image Corruptions

评估概念瓶颈模型在图像腐蚀下的可解释性，发现概念排序剧烈变化，稳定概念剪枝可提升鲁棒性。

[阅读原文](https://arxiv.org/abs/2611.40767)

## 内容

arXiv:2611.40767v1 Announce Type: new
Abstract: Concept Bottleneck Models (CBMs) route every prediction through a layer of named, human-auditable concepts, which makes their decisions inspectable. CBMs are mostly evaluated on clean benchmark images; we analyze how common image corruptions that mimic real sensor failures affect three CBMs on ImageNet and CUB. Image corruptions reduce model accuracy by up to $66$ points on ImageNet and $73$ points on CUB, depending on corruption type and severity. The damage shows mainly in the concept activations: at the harshest severity, the CLIP embedding keeps a cosine similarity of at least $0.59$ with its clean counterpart, yet the standardized concept activations are re-ranked so that the top concept changes in $82$--$91\%$ of images on ImageNet and $89$--$100\%$ on CUB on average. We find that the reordering is uneven across concepts. A per-concept shift score $d\_k$ measures how far each concept moves under corruption. A linear head retrained on the most stable concepts beats the deployed head on corrupted images for all three models, by $0.7$--$1.3$ points on ImageNet and $1.8$--$9.5$ points on CUB (severity-3 mean over ten corruption types), while a random subset of the same size never does. Clean accuracy drops by at most $0.5$ points ($1.6$ for one model). Pruning to the most stable concepts is thus a first step towards corruption-robust CBMs. We release code and checkpoints at https://github.com/kexinkk/cbm-in-the-wild.
