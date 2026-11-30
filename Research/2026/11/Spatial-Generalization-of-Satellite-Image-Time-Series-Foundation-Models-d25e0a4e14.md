---
title: "Spatial Generalization of Satellite Image Time Series Foundation Models: Role of Auxiliary Variables as Inputs or Targets in Vegetation Type Mapping"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37724"
tags: ["卫星时序", "空间泛化", "辅助变量"]
---

# Spatial Generalization of Satellite Image Time Series Foundation Models: Role of Auxiliary Variables as Inputs or Targets in Vegetation Type Mapping

构建欧洲空间泛化基准，评估卫星时序基础模型及辅助变量作输入或预训练目标的影响。

[阅读原文](https://arxiv.org/abs/2611.37724)

## 内容

arXiv:2611.37724v1 Announce Type: new
Abstract: Large-scale tree species and crop type mapping is strongly limited by the scarcity of labeled data. Foundation models (FMs) for Satellite Image Time Series (SITS) offer new opportunities by providing easy-to-use representations. However, whether these representations generalize geographically well enough for large-scale vegetation map production has not been sufficiently evaluated. In addition, a growing number of models integrate auxiliary variables, which could partly inform them about intra-class spatial variability, yet their use as inputs and as pre-training targets has rarely been compared. In this study, we introduce a benchmark that assesses spatial generalization over Europe on crop type and tree species mapping, and covers 18 transfers between spatial domains. On this benchmark, we first compare four existing SITS FMs in a realistic spatial generalization setting, where the pre-trained encoders are kept frozen. Second, we propose SEMIS, a reference backbone used to evaluate the integration of auxiliary variables as inputs or as pre-training targets. Our results show that all models exhibit a large performance drop when tested on an unseen region and that, for crop types, this drop increases with the distance between regions. They also suggest that auxiliary variables used as inputs tend to give the best in-domain scores, whereas, when used as pretraining targets, they tend to give the best cross-domain scores. However, our in-depth analysis shows that these results vary with the auxiliary variables used and with the pair of source and target regions considered.
