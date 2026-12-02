---
title: "Towards True Multispectral Vision-Language Models for Earth Observation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40970"
tags: ["多光谱", "对地观测", "视觉语言模型"]
---

# Towards True Multispectral Vision-Language Models for Earth Observation

提出多光谱遥感VLM LEO，在七个开放词汇分割与零样本分类数据集上领先3.1点。

[阅读原文](https://arxiv.org/abs/2611.40970)

## 内容

arXiv:2611.40970v2 Announce Type: replace
Abstract: Vision-language models (VLMs) are highly attractive for Earth Observation (EO), where labeled data are scarce and tasks are diverse, as they allow downstream tasks to be specified in natural language. However, general-purpose VLMs such as $\texttt{dino.txt}$ operate only on RGB inputs, ignoring the rich spectral information captured by EO sensors. Moreover, we show that existing multispectral (MS) EO VLMs perform no better with MS than with RGB inputs alone. To address this, we propose LEO, a multispectral EO VLM. We first train an MS visual backbone aligned with DINOv3 during pretraining, so that its MS features can be interpreted by the frozen $\texttt{dino.txt}$ text encoder without any image-text alignment. We then adapt only the vision-side class projection heads on MS image-text pairs, improving zero-shot classification while preserving dense capabilities. Optionally, a patch loss derived from land-cover maps adds dense guidance, yielding LEO$\_\text{LC}$. On seven MS open-vocabulary semantic segmentation and zero-shot classification datasets, LEO outperforms the best competing method trained without auxiliary semantic guidance by 7.8 points and DOFA-CLIP, the best competing method trained with it, by 3.1 points, while gaining 5.2 points from MS over RGB inputs. LEO$\_\text{LC}$ further extends this lead. Code and models will be released upon acceptance.
