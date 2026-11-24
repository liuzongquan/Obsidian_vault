---
title: "EgoStudy: How Does Scaling Egocentric Data Affect VLA and WAM Pretraining?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30490"
tags: ["EgoStudy", "自我中心数据", "VLA预训练"]
---

# EgoStudy: How Does Scaling Egocentric Data Affect VLA and WAM Pretraining?

系统研究自我中心数据规模与多样性对VLA和WAM预训练的影响，发现WAM数据有限时更强、VLA随数据增长获益更大。

[阅读原文](https://arxiv.org/abs/2611.30490)

## 内容

arXiv:2611.30490v1 Announce Type: cross
Abstract: Egocentric human manipulation data offer a scalable resource for training dexterous robot policies. However, how effectively robots can learn and benefit from these data remains unclear due to the embodiment gap between humans and robots. We present EgoStudy, a systematic, controlled study of egocentric data for robot learning. Holding the robot dataset fixed, we vary the scale and diversity of egocentric data, data processing strategies, and co-training configurations. We investigate three questions: (1) Which data processing and pretraining choices most effectively exploit egocentric data? (2) Which components of robot action prediction benefit most from scaling these data? (3) How do scaling effects differ between vision-language-action models (VLAs) and world-action models (WAMs)? Our experiments yield three main findings. First, data diversity, alignment between trajectories, and detailed language annotations are key factors in effective transfer. Second, scaling egocentric data yields larger gains in predicting end-effector translation than in predicting fine-grained finger movements. Third, WAMs perform better when egocentric data are limited, whereas VLAs exhibit greater gains as the amount of egocentric data increases. Together, these findings provide practical guidance on processing and using egocentric data to train VLAs and WAMs, while clarifying the benefits and limitations of scaling these data.
