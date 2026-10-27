---
title: "Beyond the Opening: Tracing the First Token's Persistent Influence on Reasoning Length"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34350"
tags: ["首token", "推理长度", "注意力机制"]
---

# Beyond the Opening: Tracing the First Token's Persistent Influence on Reasoning Length

论文追踪首个推理token对生成长度的持续影响，发现敏感度集中在少数生成位置，屏蔽这些位置对首token的注意力可缩小长度差距。

[阅读原文](https://arxiv.org/abs/2610.34350)

## 内容

arXiv:2610.34350v1 Announce Type: new
Abstract: Understanding how individual token choices affect reasoning length is important for characterizing reasoning models. Building on prior findings that changing the first reasoning token (hereafter, the first token) can substantially alter reasoning length, we focus on this initial choice to investigate how its influence operates during subsequent generation. One possibility is that the first token changes the early text that follows, which in turn affects reasoning length. However, replacing only the first token of an existing reasoning prefix and resuming generation substantially changes the remaining reasoning length, even though all other prefix tokens are unchanged. To trace this persistent influence, we compare next-token distributions while varying only the first token and find that sensitivity is concentrated at a small set of generation positions. Blocking attention from these positions to the first token reduces the length gap between first-token conditions. Using next-token distributions from a different first-token condition at these positions also substantially changes subsequent reasoning length. Together, these findings suggest that attention to the first token at a few sensitive positions helps sustain its length effect, illustrating how a local token choice persistently influences a sequence-level outcome.
