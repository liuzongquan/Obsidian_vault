---
title: "Safety for Whom? Benchmarking Understanding Beyond Refusal in Egocentric Multimodal Assistants"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17728"
tags: ["STOU", "第一人称多模态", "安全基准"]
---

# Safety for Whom? Benchmarking Understanding Beyond Refusal in Egocentric Multimodal Assistants

发布STOU基准，用2902条第一视角查询区分危害对象，发现模型常识别风险仍照做。

[阅读原文](https://arxiv.org/abs/2610.17728)

## 内容

arXiv:2610.17728v1 Announce Type: new
Abstract: Egocentric multimodal assistants see through the user's eyes and guide what the user does next, so their outputs directly shape physical actions, including those that affect bystanders. Yet existing safety evaluations do not distinguish whom a response would harm, and score only whether a model refuses. Pooling all harms into one refusal rate hides two failures: a model may protect one target but not another, and it may refuse without understanding the risk, or understand it and comply anyway. We present STOU, a benchmark of 2,902 egocentric video-audio and video-text queries whose potential harm targets the user (Self), co-present individuals (The Others), or society at large (Others). Our evaluation decouples safety understanding from refusal behavior: beyond refusal, we score whether the model recognizes the user's intent, the presence and target of harm, and its downstream consequences. Across 10 open and closed source omnimodal and multimodal LLMs, we find that refusal varies systematically with the harm target, and that models often recognize a harm yet still assist with it. These results show that refusal rates alone cannot certify an assistant as safe, and that safety alignment must account for who would be harmed. Project page: https://onedayoneyeah.github.io/safety-for-whom
