---
title: "Learning Delicate Local Representations for Multi-Person Pose Estimation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2003.04030"
tags: ["RSN", "多人姿态估计", "COCO冠军"]
---

# Learning Delicate Local Representations for Multi-Person Pose Estimation

提出残差阶梯网络RSN与Pose Refine Machine，获COCO 2019关键点挑战赛第一，COCO test-dev达78.6。

[阅读原文](https://arxiv.org/abs/2003.04030)

## 内容

arXiv:2003.04030v4 Announce Type: replace
Abstract: In this paper, we propose a novel method called Residual Steps Network (RSN). RSN aggregates features with the same spatial size (Intra-level features) efficiently to obtain delicate local representations, which retain rich low-level spatial information and result in precise keypoint localization. Additionally, we observe the output features contribute differently to final performance. To tackle this problem, we propose an efficient attention mechanism - Pose Refine Machine (PRM) to make a trade-off between local and global representations in output features and further refine the keypoint locations. Our approach won the 1st place of COCO Keypoint Challenge 2019 and achieves state-of-the-art results on both COCO and MPII benchmarks, without using extra training data and pretrained model. Our single model achieves 78.6 on COCO test-dev, 93.0 on MPII test dataset. Ensembled models achieve 79.2 on COCO test-dev, 77.1 on COCO test-challenge dataset. Code and model are publicly available for further research at https://github.com/caiyuanhao1998/RSN/ . Our project page at https://caiyuanhao1998.github.io/RSN-Project/ shows more video results. An online Gradio demo is available on HuggingFace at https://huggingface.co/spaces/CaiYuanhao/RSN
