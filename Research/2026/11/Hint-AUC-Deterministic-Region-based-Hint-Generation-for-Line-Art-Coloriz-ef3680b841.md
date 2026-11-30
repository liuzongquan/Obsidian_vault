---
title: "Hint-AUC: Deterministic Region-based Hint Generation for Line Art Colorization Evaluation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37315"
tags: ["Hint-AUC", "线稿上色", "评测框架"]
---

# Hint-AUC: Deterministic Region-based Hint Generation for Line Art Colorization Evaluation

提出Hint-AUC确定性区域提示生成框架，用于线稿上色算法的公平评测与训练增强。

[阅读原文](https://arxiv.org/abs/2611.37315)

## 内容

arXiv:2611.37315v1 Announce Type: new
Abstract: Line art colorization is an important design application that has been extensively studied in recent years. Focusing on usability, most approaches have been developed for interactive use where colors are specified using user hints. However, collecting a large dataset of user hints for training is challenging. As a result, a variety of approaches have emerged for generating hints for both training and evaluation, such as color dots and scribbles. Furthermore, the lack of a common evaluation framework, differences in hint generation implementations, and limited code availability reduce reproducibility. For these reasons, highly stochastic neural network-based algorithms have made it challenging to fairly evaluate and compare different approaches. In this paper, we introduce a novel evaluation framework for line art colorization algorithms that leverages deterministic region-based hints inspired by human drawing behavior. Our framework enables in-depth, fair comparisons with existing colorization models. Moreover, the same generated hints can be incorporated into training a colorization model to significantly improve the quality of the colorization results, as shown in evaluations using both deterministically and randomly sampled hints. Our evaluation is consistent with the overall human-preference results, and training with the generated hints improves colorization quality.
