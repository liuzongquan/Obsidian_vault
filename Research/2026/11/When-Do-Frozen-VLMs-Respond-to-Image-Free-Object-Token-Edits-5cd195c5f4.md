---
title: "When Do Frozen VLMs Respond to Image-Free Object-Token Edits?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.03429"
tags: ["目标token编辑", "冻结VLM", "VQA"]
---

# When Do Frozen VLMs Respond to Image-Free Object-Token Edits?

研究冻结VLM何时响应无图像的物体token编辑，发现显式编辑训练与上下文token数量是关键因素。

[阅读原文](https://arxiv.org/abs/2609.03429)

## 内容

arXiv:2609.03429v2 Announce Type: replace
Abstract: Answering what-if queries about a scene with a vision-language model (VLM) usually involves stating the assumption in text or editing the scene with a generative model. We instead move the edit to the representation level, before the model input. The image is represented as a set of object tokens, and the model receives edited tokens without accompanying patch tokens from the original image. This design rests on an open question: when do frozen VLMs actually respond to image-free object-token edits? We study this question in a simple testbed, keeping the visual encoder and language backbone frozen and training only a projector. Our analysis reveals three findings. Responsiveness depends on training: unlike standard VQA training, explicit edit training produces responsiveness in dense scenes and strengthens it in sparse scenes, across deletion, movement, and addition. Token construction and context token count shape responsiveness: the observed differences between token constructions appear to reflect more than token count alone, and responsiveness tends to weaken as surrounding context grows. Standard VQA performance and edit responsiveness are distinct: the object-token route preserves 92-96% of a matched patch-token baseline's free-form VQA accuracy, and responses depend on the input tokens. The observed trends in responsiveness, token construction, and VQA retain their direction across two remote-sensing datasets (iSAID, VRSBench) and three frozen language backbones. We release the evaluation-question generator, measurement records, scoring logs, and code.
