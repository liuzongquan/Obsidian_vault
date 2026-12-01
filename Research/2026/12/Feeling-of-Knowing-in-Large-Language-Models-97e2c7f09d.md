---
title: "Feeling of Knowing in Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04834"
tags: ["FoK", "知识失同步", "LLM校准"]
---

# Feeling of Knowing in Large Language Models

发现LLM后训练后知识更新而FoK未同步，提出双通道训练对齐自知能力。

[阅读原文](https://arxiv.org/abs/2611.04834)

## 内容

arXiv:2611.04834v2 Announce Type: replace
Abstract: Large language models (LLMs) are frequently updated through post-training techniques to maintain up-to-date knowledge in real-world deployment. Their reliability depends not only on what the LLM knows, but also on whether it knows what it knows---which we study as functional feeling of knowing (FoK). FoK serves as the underlying signal for selective generation, retrieval triggering, and model routing. Miscalibrated FoK makes systems overconfident on unknown questions or unnecessarily refuse questions they could have answered. As LLMs are updated through post-training, however, we discover that what an LLM knows can change without a corresponding update to its FoK. This creates a knowledge--FoK desynchronization challenge, where FoK estimators calibrated to the pre-trained LLM become unreliable as the model's knowledge state evolves. To address this challenge, we propose a two-channel design: a knowledge channel that changes what the LLM knows and a FoK channel that judges whether the current knowledge state supports answering. We train these channels with a three-stage procedure: on-policy supervised fine-tuning (OP-SFT) updates the knowledge channel from corrected on-policy answers, knowledge-delta FoK training (K$\Delta$-FT) trains the FoK channel over intermediate knowledge states, and FoK-guided policy optimization (FGPO) uses the judgment to generate the corresponding answer or explanation. Experiments on four datasets show that explicit FoK alignment substantially improves judgment quality on updated knowledge. The code is available at https://github.com/Applied-Machine-Learning-Lab/NeurIPS2026\_Know-thyself.
