---
title: "ValQID: Learning the Net Value of Semantic Query Groups for Web Device Identification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04576"
tags: ["ValQID", "设备识别", "语义问答"]
---

# ValQID: Learning the Net Value of Semantic Query Groups for Web Device Identification

ValQID用关系图聚合Web设备身份线索，按收益与成本自适应分配语义计算，低频厂商macro-F1提升82.1%。

[阅读原文](https://arxiv.org/abs/2611.04576)

## 内容

arXiv:2611.04576v1 Announce Type: new
Abstract: Web interfaces are widely used to access network services and manage networked devices. Identifying the vendors and types of devices behind Web interfaces is a critical step in asset inventory, security management, and risk assessment. Device identity cues are dispersed across page text, configuration fields, and management functions, and interpreting them often requires linking related Web objects. Responses and objects require different amounts of semantic analysis, so exhaustively processing all candidate content can introduce unnecessary computation. We present ValQID, which uses a relation graph to combine dispersed device identity cues, evaluates semantic questions efficiently with DSEJEV, and accounts for complementarity among semantic questions when estimating computation value. Based on the current identification state, ValQID weighs each question group's expected identification benefit against its execution cost and adaptively allocates computation to identify device vendors and types. Evaluation on real Web response data shows that ValQID achieves relative gains of up to 47.1% in joint macro-F1 and up to 82.1% in macro-F1 for low-frequency vendors over a state-of-the-art method. DSEJEV speeds up semantic processing by up to 8.58 times compared with general-purpose language models.
