---
title: "Omni-Life: Benchmarking Omnimodal Real-Time AI Assistants in People's Daily Lives"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02835"
tags: ["Omni-Life", "全模态助手", "实时交互"]
---

# Omni-Life: Benchmarking Omnimodal Real-Time AI Assistants in People's Daily Lives

发布400段视频的全模态实时助手基准，最强配置仅4.48%求助视频被完全正确处理。

[阅读原文](https://arxiv.org/abs/2611.02835)

## 内容

arXiv:2611.02835v1 Announce Type: new
Abstract: Real-time omnimodal assistants are expected to support people in everyday life, but audiovisual understanding alone does not establish whether they can provide timely and appropriate help. We introduce Omni-Life, a benchmark grounded in real-world user needs, deployment scenarios, and device-dependent observations. It combines controlled video synthesis for hazardous situations and edge cases with annotated real-world videos under a shared temporal protocol. The benchmark contains 400 videos: 290 requiring assistance, with 555 required intervention events, and 110 requiring silence throughout to test whether models can withhold unnecessary responses when no assistance is needed. We evaluate twelve configurations featuring mainstream real-time omnimodal models, jointly assessing event coverage, response content, timing, and unwanted output. At most 4.48% of videos requiring assistance are handled completely correctly. To examine practical deployment strategies, we study task reminders and response-latency tolerance. Reminders can improve recall by 17.12 percentage points but add approximately 4.6 unwanted responses per minute of reference silence. Increasing latency tolerance by 10s improves recall by at most 5.95 percentage points. These results show that existing models remain insufficient to deliver reliable assistance in real-life applications, calling for tailored model optimization in instruction following, timely proactive intervention, and withholding responses when assistance is not needed.
