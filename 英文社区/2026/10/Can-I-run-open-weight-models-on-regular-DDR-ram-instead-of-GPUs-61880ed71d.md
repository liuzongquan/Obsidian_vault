---
title: "Can I run open weight models on regular DDR ram instead of GPUs?"
source: "AI Stack Exchange"
category: "英文社区"
score: 60
published: "2026-10-29T15:39:45+08:00"
link: "https://ai.stackexchange.com/questions/50824/can-i-run-open-weight-models-on-regular-ddr-ram-instead-of-gpus"
tags: ["DDR 内存", "本地推理", "带宽瓶颈"]
---

# Can I run open weight models on regular DDR ram instead of GPUs?

提问者探讨用 DDR4/DDR5 内存替代 GPU 运行开放权重模型的可行性与速度代价。

[阅读原文](https://ai.stackexchange.com/questions/50824/can-i-run-open-weight-models-on-regular-ddr-ram-instead-of-gpus)

## 内容

If I want to run an open weight model on my local server the general assumption is that I need GPUs with enough ram to fit the model. Nvidia offers various GPUs in the RTX series and there are a few other options as well. I was pondering whether I can use regular DDR4 or DDR5 ram on a server instead.

DDR ram is much cheaper than GPUs and in a corporate setting one may already have a server with say 0.5 TB or 1 TB DDR ram already standing around for other uses. That would allow running some fairly large models. My understanding is that the key difference between GPUs and DDR ram is the access speed, with values around 25-100 GB/s for DDR ram versus 936 GB/s or 1792 GB/s for RTX GPUs.

Is that the major difference and does a factor 20 in access speed translate to roughly a factor of 20 in AI model response time? On GPUs for most common queries you get a response in a few seconds so if I'm willing to way for a couple of minutes instead is that the only drawback for switching to cheaper DDR ram?
