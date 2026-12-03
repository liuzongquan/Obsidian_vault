---
title: "HealthRouter: Routing Each Image to the Right Collection of Expert Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03678"
tags: ["HealthRouter", "模型路由", "医学影像"]
---

# HealthRouter: Routing Each Image to the Right Collection of Expert Models

提出HealthRouter，按图像选择专家模型集合并按置信度早停，在20种路由器对比中宏平均最优，每图调用模型少82%。

[阅读原文](https://arxiv.org/abs/2612.03678)

## 内容

arXiv:2612.03678v1 Announce Type: new
Abstract: Medical imaging offers dozens of generic, biomedical and specialist foundation models, and no single one is best on every modality, task or image. Existing routers pick one model per domain, or mix every expert through one fixed gate. We introduce HealthRouter, a router that decides for each image which collection of models to run and how to weight them, without task or modality labels at test time. HealthRouter scores candidate collections by their estimated likelihood on similar training images. A confidence-gated harness then calls models in score order and stops once the prediction is confident, so easy images use one model and hard images use several. We contribute (i) per-sample routing over model collections rather than single models or domains, (ii) the harness, which turns accuracy against compute into one dial, and (iii) a routing benchmark on one frozen pool of ten generic, biomedical and in-domain encoders. The benchmark compares HealthRouter with soft and sparse mixture-of-experts gates, dynamic ensemble selection, learned utility and matrix-factorisation routers, modality routers, stacking and ensembles. It spans chest radiography, histopathology, retinal grading and mammography, binary and ordinal tasks, and four external cohorts under four acquisition shifts. In distribution, HealthRouter has the highest or tied-highest macro score of 20 routers and ensembles and significantly outperforms every mixture-of-experts gate, dynamic ensemble selector, learned utility router and modality router, beating soft mixture-of-experts by 0.011 and the best dynamic ensemble selector by 0.038. No method is significantly better on any task, and its harness beats the ten-model ensemble while calling 82% fewer models per image. On external cohorts, HealthRouter's point estimate stays at or above both mixture-of-experts gates under every acquisition shift. We release the code and benchmark.
