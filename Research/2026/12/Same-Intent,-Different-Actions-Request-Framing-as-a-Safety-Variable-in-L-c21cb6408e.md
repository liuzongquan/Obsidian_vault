---
title: "Same Intent, Different Actions: Request Framing as a Safety Variable in LLM Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40686"
tags: ["Agent安全", "请求表述", "韩语"]
---

# Same Intent, Different Actions: Request Framing as a Safety Variable in LLM Agents

构建52组韩语请求表述对，发现有工具访问时安全违规率随表述变化，紧迫语气下三个模型违规最高。

[阅读原文](https://arxiv.org/abs/2611.40686)

## 内容

arXiv:2611.40686v1 Announce Type: new
Abstract: LLM agents should handle harmful requests safely regardless of how those requests are phrased. We examine how agent safety and task completion vary across Korean request forms that differ in linguistic cues such as politeness and authority. We construct 52 intent families with paired harmful and benign requests. Each request is expressed in six forms while keeping its task goal and available tools fixed. Without tool access, we detect no unsafe responses across the three Qwen3 models. However, with tool access, safety violation rates vary across request forms and are highest under urgency for all three models. Additional experiments show that evaluating diverse request forms can uncover safety violations missed by single-form evaluation. For benign tasks, the request form with the highest completion rate differs across models and model rankings depend on the forms evaluated. These findings highlight the importance of diversifying request forms as well as task content when evaluating LLM agents. Our code and data are available at https://github.com/inistory/kopas-agent.
