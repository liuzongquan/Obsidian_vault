---
title: "When Stillness Looks Fake: Mouth Dynamics Bias in Deepfake Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38821"
tags: ["深度伪造检测", "嘴部动态", "评测偏差"]
---

# When Stillness Looks Fake: Mouth Dynamics Bias in Deepfake Detection

发现真实视频中嘴部动作越少被判定为伪造的分数越高，该偏差影响多数SOTA检测器且可被利用规避。

[阅读原文](https://arxiv.org/abs/2611.38821)

## 内容

arXiv:2611.38821v1 Announce Type: new
Abstract: Deepfake detectors perform well on standard benchmarks, but accuracy alone reveals little about the cues they rely on. We identify a mouth dynamics bias: in real videos, the same person receives higher fake scores when their mouth moves less. This bias affects nearly all state-of-the-art detectors we evaluate and is strongest in temporal models. Controlled lip animations show that this dependence can be exploited: increasing mouth motion of manipulated videos can halve their detection rate. We trace a plausible source of the bias to FaceForensics++, where reduced mouth motion correlates with manipulation. Because its test split shares this correlation, standard benchmark evaluation can overlook the bias. Finally, a mouth-dynamics-aware score correction substantially reduces the bias for unseen individuals from the calibration dataset but does not reliably transfer across datasets. The code will be released upon acceptance of the article.
