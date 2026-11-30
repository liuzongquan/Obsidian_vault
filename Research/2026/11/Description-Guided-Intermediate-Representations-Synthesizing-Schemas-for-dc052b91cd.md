---
title: "Description-Guided Intermediate Representations: Synthesizing Schemas for Smart Home Automation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36829"
tags: ["SmartThings", "中间表示", "自动化生成"]
---

# Description-Guided Intermediate Representations: Synthesizing Schemas for Smart Home Automation

提出描述引导的中间表示方法，用LLM自动设计IR将自然语言转为SmartThings例程，离线准确率达98%。

[阅读原文](https://arxiv.org/abs/2611.36829)

## 内容

arXiv:2611.36829v1 Announce Type: new
Abstract: SmartThings, Samsung Electronics' smart home platform with hundreds of millions of registered users, provides automations called routines that execute actions when specified conditions are met. We develop a library that converts natural-language requests into these routines. We automate its design with a high-performance LLM, iteratively refining it for a separate LLM that generates routines in the service. The platform's JSON requires complex nesting and explicit value types that LLMs often generate incorrectly. An intermediate representation (IR) can express behavior more simply. However, designing its schema from routine JSON can reproduce that complexity, leaving LLMs with complex structures to generate. We propose Description-Guided IR. We generate natural-language descriptions from requests and paired routine examples, preserving behavior while excluding the platform's JSON structure. Requests and descriptions guide automatic design of the IR's format and semantics. Conversion code transforms LLM-generated IR into final routines. RoutineGen Refiner implements this process, evaluating routines from the service LLM and incorporating failure analysis and developer review. The library is deployed in SmartThings Pet Care Assistant. With the same service LLM, mean offline accuracy was 98% with Description-Guided IR, 95% with IR designed from routine JSON, and 85% with direct generation without IR.
