---
title: "Decoding What iOS Location Services Send to Apple: An LLM Is an Unreliable Analyst but a Useful Toolmaker"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21597"
tags: ["protobuf", "逆向工程", "LLM工具"]
---

# Decoding What iOS Location Services Send to Apple: An LLM Is an Unreliable Analyst but a Useful Toolmaker

用前沿模型重建iOS定位服务protobuf模式多数含错，但LLM可写出经可验证的Extractor工具可靠恢复模式。

[阅读原文](https://arxiv.org/abs/2610.21597)

## 内容

arXiv:2610.21597v1 Announce Type: cross
Abstract: Reverse engineering the data formats used by mobile software is skilled and slow, and using AI to assist with it is attractive. We evaluate this for the protobuf messages that an iPhone sends to Apple's location services. Working from Apple's binaries, we use two frontier models (Claude Opus 4.8, Codex GPT Sol 5.6) to reconstruct the schemas of protobufs observed in network traffic. The great majority of the schemas contain substantial errors, and these are hard to detect because the schemas are internally consistent. Direct AI use is therefore unsuitable for forensic and privacy analysis. AI can, however, write reliable analysis tools when their output can be validated. We use Claude to write a Python tool, Extractor, that reliably recovers protobuf schemas from Apple binaries. We validate it against binaries compiled from schemas with known answers, previously published schemas, and network measurements. We demonstrate the use of Extractor to decode and analyse the location services network traffic of a jailbroken iPhone 8 (iOS 16.7.11).
