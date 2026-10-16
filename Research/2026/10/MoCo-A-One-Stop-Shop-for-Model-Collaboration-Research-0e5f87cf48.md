---
title: "MoCo: A One-Stop Shop for Model Collaboration Research"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 85
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2601.21257"
tags: ["MoCo", "模型协作", "开源库"]
---

# MoCo: A One-Stop Shop for Model Collaboration Research

发布MoCo库，集成26种模型协作方法和25个评测数据集，多数协作策略优于单模型。

[阅读原文](https://arxiv.org/abs/2601.21257)

## 内容

arXiv:2601.21257v3 Announce Type: replace
Abstract: Advancing beyond single monolithic language models (LMs), recent research increasingly recognizes the importance of model collaboration, where multiple LMs collaborate, compose, and complement each other. Existing research on this topic has mostly been disparate and disconnected, from different research communities, and lacks rigorous comparison. To consolidate existing research and establish model collaboration as a school of thought, we present MoCo: a one-stop Python library of executing, benchmarking, and comparing model collaboration algorithms at scale. MoCo features 26 model collaboration methods, spanning diverse levels of cross-model information exchange such as routing, text, logit, and model parameters. MoCo integrates 25 evaluation datasets spanning reasoning, QA, code, safety, and more, while users could flexibly bring their own data. Extensive experiments with MoCo demonstrate that most collaboration strategies outperform models without collaboration in 61.0% of (model, data) settings on average, with the most effective methods outperforming by up to 25.8%. We further analyze the scaling of model collaboration strategies, the training/inference efficiency of diverse methods, highlight that the collaborative system solves problems where single LMs struggle, and discuss future work in model collaboration, all made possible by MoCo. We envision MoCo as a valuable toolkit to facilitate and turbocharge the quest for an open, modular, decentralized, and collaborative AI future.
