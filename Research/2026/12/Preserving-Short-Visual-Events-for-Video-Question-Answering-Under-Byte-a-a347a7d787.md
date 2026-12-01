---
title: "Preserving Short Visual Events for Video Question Answering Under Byte and Token Budgets"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38895"
tags: ["视频问答", "稀疏帧选择", "视觉token"]
---

# Preserving Short Visual Events for Video Question Answering Under Byte and Token Budgets

在字节与token双预算下比较视频表示，392 token事件表示答对98题，优于均匀与自适应选帧。

[阅读原文](https://arxiv.org/abs/2611.38895)

## 内容

arXiv:2611.38895v1 Announce Type: new
Abstract: Sparse frame selection can miss transient cues needed for video question answering. We evaluate video representations that scan every source frame, store timestamped RGB states, and feed a frozen Qwen3-VL-4B through its native visual interface. We measure transmitted bytes and visual tokens independently. On 280 HERBench questions from ten videos, a 392-token event representation answers 98 correctly, compared with 92 for uniform selection and 79 for full-scan adaptive selection. Flattening local event appearance on the same packet reduces performance to 69 correct, a paired difference of 10.4 percentage points (video-bootstrap 95% interval, 6.8 to 14.3). On a separate 45-video educational and scientific cohort, regional refresh answers 66 of 222 questions at 392 tokens. Uniform and adaptive 100-frame inputs answer 67 and 66 at 4,900 tokens. On 75 timestamped questions, regional-cache retrieval answers 19 correctly, compared with 15 and 12 from the two 100-frame caches. In a 12-video diagnosis, a dense H.264 cache preserves more measured one-second changes than either 100-frame cache, while answering fewer questions. These results identify settings in which timestamped local appearance is useful and quantify a gap between retaining visual changes and using them to answer questions.
