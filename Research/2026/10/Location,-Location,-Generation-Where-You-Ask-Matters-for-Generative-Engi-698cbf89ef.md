---
title: "Location, Location, Generation: Where You Ask Matters for Generative Engine Optimization"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24081"
tags: ["GEO", "地理位置", "引用来源"]
---

# Location, Location, Generation: Where You Ask Matters for Generative Engine Optimization

受控审计发现生成式搜索引擎按不同渠道获取用户位置，ChatGPT依据声明位置、Gemini依据网络所在国，引用来源随之变化。

[阅读原文](https://arxiv.org/abs/2610.24081)

## 内容

arXiv:2610.24081v1 Announce Type: cross
Abstract: Generative search engines answer local and commercial questions with a written answer and a few cited sources. A growing practice of generative engine optimization (GEO) monitors which sources and brands these answers show, typically from a single place. In this paper, we present a controlled audit of how the user's location changes the sources that generative engines cite. We ask 300 questions of ChatGPT with 19 declared locations, and of ChatGPT and Gemini from five network locations, each twice to measure run-to-run noise (31,200 answers). The engines take location from different channels. ChatGPT follows the location an application declares, down to the city: it writes the place into its own searches, and its search backend localizes results even when the queries name no place. It ignores the network. Gemini ignores the declared location and follows the country of the network, changing most of its sources even for questions that do not depend on place. The businesses the answers recommend change with the sources. Thus, visibility in generative search is specific to the user's location, and audits must control both channels.
