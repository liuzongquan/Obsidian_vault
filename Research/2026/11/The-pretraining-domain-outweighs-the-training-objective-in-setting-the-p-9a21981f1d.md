---
title: "The pretraining domain outweighs the training objective in setting the privacy-utility trade-off of differentially private medical image analysis"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.19618"
tags: ["差分隐私", "医学影像", "预训练域"]
---

# The pretraining domain outweighs the training objective in setting the privacy-utility trade-off of differentially private medical image analysis

在59万张胸片上发现预训练数据域比训练目标更决定差分隐私医疗影像的隐私-效用权衡。

[阅读原文](https://arxiv.org/abs/2601.19618)

## 内容

arXiv:2601.19618v4 Announce Type: replace-cross
Abstract: Differential privacy limits how much each training image can influence a medical imaging model but lowers its diagnostic accuracy. Pretrained weights reduce this loss. It is unknown whether the pretraining objective or domain improves accuracy more. Here we train chest radiograph classifiers under differential privacy from five starting points on 591,884 radiographs from five datasets. We show that supervised pretraining on chest radiographs ranks first in 24 of 25 combinations of dataset and privacy setting. Measured by the area under the receiver operating characteristic curve, its lead over supervised pretraining on natural images is 2.6% without privacy and 15.3% at the strictest budget. From that starting point, changing the domain improves this area 2.2 to 3.7 times more than changing the objective. Private pretraining on chest radiographs lowers this area by about 5% under privacy but outperforms the three starting points without patient data at the strictest budget. Under privacy, supervised chest radiograph pretraining leads in the worst-performing demographic subgroup.
