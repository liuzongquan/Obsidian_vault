---
title: "Look Before You Launch: Learned Throughput Prediction for Hardware Selection in a Production Training Fleet"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04057"
tags: ["LEAP", "吞吐预测", "训练集群"]
---

# Look Before You Launch: Learned Throughput Prediction for Hardware Selection in a Production Training Fleet

介绍LEAP性能预测服务，在生产训练集群中路由任务，估计节省约3%训练算力成本。

[阅读原文](https://arxiv.org/abs/2611.04057)

## 内容

arXiv:2611.04057v1 Announce Type: new
Abstract: In mixed-vendor accelerator fleets, many training jobs can run on several hardware types, and the best choice depends on each job's throughput on each type. Routing a job needs a throughput estimate for every candidate type before the job runs. We present LEAP, a machine learning performance prediction service that predicts each training job's throughput on every candidate hardware type at submission time and ranks the candidates by predicted throughput per unit cost. It routes tens of thousands of training job attempts a day across hundreds of different model types and more than 20 hardware types in a production fleet. LEAP predicts throughput from submission-time training configuration, including each job's prior throughput. LEAP reaches an accuracy of 77% over 30 nightly retrains, higher than the lookup table it replaced and at least as high as every alternative model we tested, including fine-tuned language models. Over six months, the share of eligible training GPU-hours that received a ranking by LEAP grew from 58% to 95%, and we estimate that it saves about 3% of training computational cost. In this paper, we identify the drivers that actually move accuracy and those that do not. We offer these as lessons for teams building performance predictors at fleet scale.
