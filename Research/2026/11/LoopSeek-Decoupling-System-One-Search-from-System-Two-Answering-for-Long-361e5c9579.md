---
title: "LoopSeek: Decoupling System One Search from System Two Answering for Long Video Understanding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28635"
tags: ["LoopSeek", "长视频理解", "证据搜索"]
---

# LoopSeek: Decoupling System One Search from System Two Answering for Long Video Understanding

提出LoopSeek解耦证据搜索与答案生成，由非思考角色智能体以类型化决策导航视频窗口树，五个长视频基准平均准确率由53.5升至63.9。

[阅读原文](https://arxiv.org/abs/2611.28635)

## 内容

arXiv:2611.28635v2 Announce Type: replace-cross
Abstract: Long video question answering requires finding relevant evidence before reasoning over it. With a limited frame budget, single-pass frame selection can miss critical evidence, while adaptive search often relies on repeated text generation to decide where to look. We introduce LoopSeek, a framework that decouples evidence search from answer generation through a division of labor between a non-thinking System I and a generative System II. Our key insight is that search can be expressed as a sequence of small, typed decisions, allowing System I to find the evidence that System II needs. Four System I role agents navigate a tree of video windows and coordinate through probability outputs to select frames, assess evidence, and revise the search without generating text. To align search with System II, System I learns from annotated evidence on questions that System II answers correctly only from that evidence, and the verifier's evidence estimates steer the search without calling System II, which stays frozen and answers once from the selected frames. On five long-video benchmarks, with a frozen Qwen3-VL-8B reading 32 frames, LoopSeek improves average accuracy from 53.5 to 63.9 over the uniform baseline and takes 32--80% less GPU time per question than agentic methods.
