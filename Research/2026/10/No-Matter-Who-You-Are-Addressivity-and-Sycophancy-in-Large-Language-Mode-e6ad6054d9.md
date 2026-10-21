---
title: "No Matter Who You Are: Addressivity and Sycophancy in Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25728"
tags: ["谄媚", "地址性", "稀疏自编码器"]
---

# No Matter Who You Are: Addressivity and Sycophancy in Large Language Models

用稀疏自编码器提取地址性方向，发现后训练将地址性与谄媚关联，模型对任何被识别受众都更易谄媚。

[阅读原文](https://arxiv.org/abs/2610.25728)

## 内容

arXiv:2610.25728v1 Announce Type: new
Abstract: Sycophancy, where an LLM becomes overly agreeable, deferential, or flattering toward the user, has been identified as a major failure mode. While post-training has been implicated as a cause, how it internally gives rise to sycophantic behavior remains insufficiently understood. Post-training transforms the model's output from text completion into utterances directed toward an addressee, thereby giving the output \textit{addressivity}. We hypothesize that the accompanying pressure to follow the addressee's instructions and align with their preferences links this addressivity to sycophancy. To test this, we use Sparse Autoencoders to extract addressivity directions from pre-trained and post-trained models and examine their relationship with sycophancy. Steering models with addressivity directions can amplify or suppress sycophancy, and this effect is observed only in post-trained models. Furthermore, comparing the internal mechanisms of both model types confirms that the association between addressivity and sycophancy is strengthened through post-training. Finally, through a controlled post-training experiment, we find that models are sycophantic not toward a specific addressee but toward any recognized addressee, suggesting that the presence of an addressee, rather than the addressee's identity, is what elicits sycophancy.
