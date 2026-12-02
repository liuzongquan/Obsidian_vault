---
title: "Answer or Abstain? Point-Token Evidence for Frozen 3D-LLMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00479"
tags: ["证据头", "3D-LLM", "弃答"]
---

# Answer or Abstain? Point-Token Evidence for Frozen 3D-LLMs

为冻结的3D-LLM加入基于点token的证据头判断作答或弃答，多数不可解问题上弃答率显著上升而常规精度基本不变。

[阅读原文](https://arxiv.org/abs/2612.00479)

## 内容

arXiv:2612.00479v1 Announce Type: new
Abstract: A good 3D-LLM should describe a point cloud fluently and still indicate when it can't answer. For example, every option is wrong, the question does not match the geometry, or the requested attribute is absent. Training the backbone to refuse couples that behavior with every other capability. This paper tests a narrower hypothesis: the projected point-token sequence of a frozen 3D-LLM, conditioned on the question, is enough to decide whether to answer or not. We introduce an evidence head that pools those tokens with the question, scores answer vs. abstain, and either emits a fixed refusal or leaves decoding unchanged. We apply this method to MiniGPT-3D (ACM MM'24) and GreenPLM (AAAI'25). We experiment with four unsolvable families: absent answer detection (AAD), incompatible answer set detection (IASD), incompatible visual question detection (IVQD), and unsolvable open-ended (OE). We test with 3D-FRONT, Crops3D, and Grocery-in-the-Wild (GIW529). We find that in most cases unsolvable abstention rises substantially while standard accuracy moves little. Each accuracy is the share of items that an open-weight model, used for reproducibility, marks as consistent with the answer key. Three question-only ablations show that the question text sometimes produces refusal, and that the point tokens add further refusals.
