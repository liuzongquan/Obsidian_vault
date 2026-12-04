---
title: "Next-WAM: Any-to-any World Action Model for Robotic Manipulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05971"
tags: ["Next-WAM", "世界动作模型", "LIBERO"]
---

# Next-WAM: Any-to-any World Action Model for Robotic Manipulation

提出基于Mixture-of-Transformers的任意到任意世界动作模型Next-WAM，融合理解、生成与动作专家，LIBERO成功率98.4%、LIBERO-Plus 72.5%。

[阅读原文](https://arxiv.org/abs/2612.05971)

## 内容

arXiv:2612.05971v1 Announce Type: cross
Abstract: Vision-Language-Action (VLA) models and World-Action Models (WAMs) have advanced robot manipulation by leveraging multimodal understanding and predictive modeling, respectively. Nevertheless, both paradigms struggle to jointly reason over task intent, forecast visual outcomes, and output precise actions. In this work, we introduce Next-WAM, an any-to-any World-Action Model that unifies these capabilities within a single multimodal framework. Built upon a Mixture-of-Transformers (MoT) architecture, our model consists of understanding, generation, and action experts with disjoint parameters and structured joint attention. It fuses modality-specific encodings while enabling cross-modal information exchange. Powered by this design, Next-WAM consumes visual history, produces subtask text as control guidance, predicts future observations, and outputs continuous action chunks. Notably, by masking future-image latents from the action attention stream, Next-WAM leverages visual prediction to supervise control representations, without needing to generate future images at action inference time. Trained without extra embodied pretraining, Next-WAM attains 98.4\% success on LIBERO and 72.5\% on LIBERO-Plus, outperforming Fast-WAM by 0.8\% and 21.0\%, respectively. Real-robot experiments further validate Next-WAM's capacity to reason from task instructions for manipulation. Source code and checkpoints will be made public.
