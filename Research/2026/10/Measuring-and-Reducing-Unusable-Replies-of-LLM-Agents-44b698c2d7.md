---
title: "Measuring and Reducing Unusable Replies of LLM Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19659"
tags: ["回复可用性", "LLM Agent评测", "读者模型"]
---

# Measuring and Reducing Unusable Replies of LLM Agents

提出回复可用性指标并用读者模型测量，在七个家族八个模型480条回复中54%失败、最佳模型仍失败30%，明确要求与二次改写可分别将失败率降至0.43与0.36。

[阅读原文](https://arxiv.org/abs/2610.19659)

## 内容

arXiv:2610.19659v1 Announce Type: new
Abstract: People delegate multi-step work to LLM agents and read only the reply that the agent hands back. Current evaluation scores task completion and the faithfulness of reports, and it leaves open whether the requester can understand and use the reply. We call this property reply usability and measure it with a reader model that takes the requester's position and tests whether the reply can be interpreted from what the requester has seen, is in the requester's language and answers the request. Its agreement with the majority of five annotators lies within the range of the individual annotators. Across eight models from seven families, 54% of 480 replies fail, and the best model still fails on 30%. Failed replies mostly point to material the requester has not seen or use labels that the agent coined during its work. Stating explicit requirements for the reply reduces the failure rate from 0.52 to 0.43 together with errors and omissions, and a secondary model that rewrites the reply reduces it to 0.36, which human annotators confirm in a blind comparison. Reply usability can thus be scored alongside task success and improved with one appended message or one call to a secondary model.
