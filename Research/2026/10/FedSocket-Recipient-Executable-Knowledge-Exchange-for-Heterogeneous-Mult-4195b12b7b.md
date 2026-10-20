---
title: "FedSocket: Recipient-Executable Knowledge Exchange for Heterogeneous Multimodal Federated Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.37582"
tags: ["FedSocket", "联邦学习", "多模态"]
---

# FedSocket: Recipient-Executable Knowledge Exchange for Heterogeneous Multimodal Federated Learning

提出FedSocket，以接收方可执行的共享Q连接异构多模态联邦模型，交换参数与计数。

[阅读原文](https://arxiv.org/abs/2609.37582)

## 内容

arXiv:2609.37582v2 Announce Type: replace-cross
Abstract: Federated knowledge must remain usable by recipients with different modalities, private architectures, and tasks. We present FedSocket, which makes recipient execution a design requirement of the exchanged model. A shared Q combines recipient-computable inputs, task-owned outputs, and ownership-aware aggregation, connecting heterogeneous private models through a common prediction interface. Private models teach local Q copies; the returned Q supports local learning and Joint inference, with only Q parameters and counts exchanged. Across six datasets, FedSocket improves missing-modality recipient accuracy over Local by 14.44 and 15.51 percentage points on MELD and UCF-51. Under matched inference capacity, Joint exceeds independent ensembles by 11.06 points in UCF-51 accuracy and 4.87 points in mean bidirectional Flickr30k R@1. Joint also improves over Q alone on all four heterogeneous endpoints, demonstrating the value of combining local and exchanged predictions. Teacher controls, sharing-path interventions, and component factorials identify the roles of supervision, sharing, and deployment. FedSocket makes exchanged knowledge directly usable from federated training to recipient inference.
