---
title: "Proxy Metrics Can Hide Downstream Collapse: A Case Study on Compressed Cellular Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31243"
tags: ["代理指标", "量化压缩", "细胞分割"]
---

# Proxy Metrics Can Hide Downstream Collapse: A Case Study on Compressed Cellular Segmentation

研究Cellpose-SAM后训练量化，发现输出代理指标难以预测下游细胞分割掩码保留。

[阅读原文](https://arxiv.org/abs/2611.31243)

## 内容

arXiv:2611.31243v1 Announce Type: cross
Abstract: Post-training compression of vision models is commonly screened using output-level proxies such as normalized RMSE (NRMSE), cosine similarity, and flow angular error. We evaluated post-training quantization of Cellpose-SAM, a promptless Segment-Anything model for cellular instance segmentation, on a stratified 245-field panel spanning BBBC038, BBBC039, and NIST iPSC images across density regimes. These proxies failed to reliably predict downstream mask retention under activation quantization. Angular error saturated at 90{\deg} from A8 through A2, while cosine and NRMSE preserved rank-order information without providing an interpretable acceptance threshold. At W8A8-cal-QDQ, cosine similarity was 0.944 despite 89/245 empty masks; moreover, performance varied sharply by modality, with BBBC039 yielding 0/47 empty masks versus 63/99 for NIST iPSC fields at the same proxy footprint. Across five modality-density strata, cosine similarity and empty-mask rate showed weak rank agreement (\r{ho}=~0.3), with the highest-cosine stratum producing the second-worst downstream outcome. Below A8, all modalities collapsed to 245/245 empty fields. By contrast, ternary weight quantization produced a 12.08x storage reduction and was correctly identified as catastrophic by the proxies. These results show that FP32-referenced output proxies are insufficient as standalone acceptance criteria for promptless dense-prediction models; compression should instead be validated against downstream retention stratified by deployment-relevant imaging conditions.
