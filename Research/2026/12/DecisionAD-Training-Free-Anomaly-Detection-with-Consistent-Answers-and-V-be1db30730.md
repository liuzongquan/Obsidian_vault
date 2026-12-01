---
title: "DecisionAD: Training-Free Anomaly Detection with Consistent Answers and Visual Evidence"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41111"
tags: ["DecisionAD", "零样本异常检测", "证据图"]
---

# DecisionAD: Training-Free Anomaly Detection with Consistent Answers and Visual Evidence

提出DecisionAD，免训练异常检测，输出一致答案与证据图，工业数据AUROC达88.2。

[阅读原文](https://arxiv.org/abs/2611.41111)

## 内容

arXiv:2611.41111v1 Announce Type: new
Abstract: Decision models answer typed questions with a probability for each answer instead of free-form text. Several of them now accept images, which allows an image to be inspected by asking whether it shows a defect, without defect data or task-specific training. On industrial images, the best of seven commercial decision models achieves a higher image-level AUROC than zero-shot anomaly detection (ZSAD) methods trained on auxiliary defect data. However, three challenges remain for reliable deployment. (i) Their answers are inconsistent, as the probability of a defect differs by up to 0.38 on average between asking whether an image is anomalous and asking whether it is normal. (ii) An answer shows neither what it is based on nor where the defect is. (iii) Every answer requires a large vision-language model behind an API, at fewer than two images per second under sequential requests. We present DecisionAD, a training-free anomaly detector with the decision-model interface. It answers consistently, shows its evidence, and runs on site. (i) It reads only the polarity of the question and therefore yields the same probability of a defect for both questions whenever the polarity is parsed. (ii) It computes each answer with an evidence map, which marks the patches that support the answer and those rare within the image. (iii) It uses a frozen vision encoder and its paired text encoder, at 25 images per second on one GPU. On five industrial datasets, DecisionAD achieves the highest mean image-level AUROC (88.2) among 12 reproduced ZSAD methods and the seven decision models. It processes images about 15x faster than these models under sequential requests.
