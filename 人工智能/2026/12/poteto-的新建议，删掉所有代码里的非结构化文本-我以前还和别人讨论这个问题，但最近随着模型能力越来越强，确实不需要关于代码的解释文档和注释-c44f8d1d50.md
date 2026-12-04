---
title: "poteto 的新建议，删掉所有代码里的非结构化文本\n\n我以前还和别人讨论这个问题，但最近随着模型能力越来越强，确实不需要关于代码的解释文档和注释了\n\n我前段时间也清理了一波，用于记录架构的文档。\n\n..."
source: "歸藏(guizang.ai)(@op7418)"
category: "人工智能"
score: 70
published: "2026-12-04T09:23:36+08:00"
link: "https://x.com/op7418/status/2128661464835854829"
tags: ["poteto", "非结构化文本", "代码注释"]
---

# poteto 的新建议，删掉所有代码里的非结构化文本

我以前还和别人讨论这个问题，但最近随着模型能力越来越强，确实不需要关于代码的解释文档和注释了

我前段时间也清理了一波，用于记录架构的文档。

...

歸藏认同 poteto 的建议，认为模型变强后代码解释文档与注释反而可能误导后续 Agent。

[阅读原文](https://x.com/op7418/status/2128661464835854829)

## 内容

poteto 的新建议，删掉所有代码里的非结构化文本  
  
我以前还和别人讨论这个问题，但最近随着模型能力越来越强，确实不需要关于代码的解释文档和注释了  
  
我前段时间也清理了一波，用于记录架构的文档。  
  
因为每次模型生成都有可能有幻觉，代码是能通过一些自动化的测试和检查的规避。  
  
但是这些文档和非结构化代码其实没有办法通过检查，万一有个地方有幻觉，所以就有可能错误地引导后续的 agent

![lauren](https://pbs.twimg.com/profile_images/2093473719830315008/oo09g1Ov_normal.jpg)

lauren@poteto

increasingly feel like most if not all of the unstructured text you have in your codebase is a liability  
  
if you're being disciplined about it you should run evals. you may be surprised to see that it can hurt model performance  
  
much better to make it obvious in code so no text is needed

[🔗 View Quoted Tweet](https://x.com/poteto/status/2128593148456898836)

💬6🔄0❤️5👀1669📊5
