---
title: "Watermarking Should Be Treated as a Monitoring Primitive"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.13095"
tags: ["水印监测", "归因识别", "密钥绑定"]
---

# Watermarking Should Be Treated as a Monitoring Primitive

论证水印应作为监测原语评估，展示内部与外部观察者可归因生成内容，并呼吁报告归因准确率。

[阅读原文](https://arxiv.org/abs/2605.13095)

## 内容

arXiv:2605.13095v4 Announce Type: replace-cross
Abstract: Watermarking is a primary means for providers of generative models to meet legal requirements to mark synthetic content. A watermark embeds a hidden signal into generated content that a detector holding a secret key can later recover. Its security is evaluated primarily against adversaries who remove or forge this signal in individual outputs. We argue that watermarking should also be evaluated and governed as a \emph{monitoring primitive}, because the same signal can link outputs to the entity that generated them. We show that (i) internal observers with detector access attribute outputs to individual entities even under zero-bit watermarks, which encode no identity, when each entity holds its own key, and (ii) external observers without keys or detectors identify the source of unseen text and image outputs in the configurations we test. Both depend on deployment choices that evaluations do not report, namely how fine-grained and persistent the bindings between keys and entities are and who may query the detector. We call for evaluations to report attribution and identification accuracy alongside robustness, and for governance to limit these bindings and detector access.
