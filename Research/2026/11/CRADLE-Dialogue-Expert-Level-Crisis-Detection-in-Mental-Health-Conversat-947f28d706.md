---
title: "CRADLE-Dialogue: Expert-Level Crisis Detection in Mental Health Conversations"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.10380"
tags: ["CRADLE-Dialogue", "危机检测", "心理健康对话"]
---

# CRADLE-Dialogue: Expert-Level Crisis Detection in Mental Health Conversations

发布600段多轮对话的临床标注危机检测基准与Alert-Confirm协议，并开源32B模型。

[阅读原文](https://arxiv.org/abs/2606.10380)

## 内容

arXiv:2606.10380v4 Announce Type: replace
Abstract: Real-world crisis intervention is inherently conversational, yet existing research largely focuses on static texts. When applied to multi-turn dialogues, current models exhibit significant performance degradation, struggling to track risk signals that emerge as context evolves. To address this gap, we introduce CRADLE-Dialogue, a clinician-annotated benchmark for turn-level crisis detection in conversational settings. The dataset features 600 dialogues with multi-label annotations across clinically grounded risks, including suicide ideation, self-harm, and child abuse, distinguishing past from ongoing risk. We further propose an Alert-Confirm evaluation protocol that distinguishes early warning signals (Alert) from turns where a specific crisis becomes explicitly identifiable (Confirm), reflecting the clinical need to intervene before risk becomes explicit. Experiments show that identifying when risk emerges is much harder than recognizing that it exists: models achieve only mid-40% to high-60% Micro F1. Additionally, we release a synthetic training corpus and a 32B-parameter model that substantially outperforms existing open-source models and achieves competitive or superior results against proprietary models across turn-level, dialogue-level, and confirm-only evaluation settings. We further validate our model on real patient interviews, demonstrating its ability to generalize beyond synthetic conversations.
