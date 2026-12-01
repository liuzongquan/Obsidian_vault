---
title: "Detecting Missing Expected Events in Temporal Grounding with Opposite-Action Videos"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38002"
tags: ["时间定位", "遗漏检测", "对立动作视频"]
---

# Detecting Missing Expected Events in Temporal Grounding with Opposite-Action Videos

构建带对立动作视频的标注测试，六个视频定位模型对相反事件漏报率比无关视频高26.8-43.4个百分点。

[阅读原文](https://arxiv.org/abs/2611.38002)

## 内容

arXiv:2611.38002v1 Announce Type: new
Abstract: A video-language grounder should be able to detect both when an event occurs and when it does not occur, which is an omission anomaly. However, previous tests involve either unrelated videos or language model edited sentences. The latter can be identified based on their content. We maintain the original sentences, and pair them with videos annotated to indicate that the event does not occur. These may show the opposite event occurring. Annotations were verified by human raters on a sample. On a held out test set, six video-language grounders from three model families flag videos showing opposite events less frequently (by 26.8 to 43.4 percentage points) than unrelated videos. When a grounder is trained to reject altered sentences, it performs better than the baseline model on that altered sentence benchmark, but not on the opposite-action videos. A previously existing training-free test, which asks the same yes/no question with frames in order and reversed, can catch many of these missed examples at the cost of approximately 5 additional false alarms per 100 original videos. Real videos showing opposite events should be included in tests of detecting event absence.
