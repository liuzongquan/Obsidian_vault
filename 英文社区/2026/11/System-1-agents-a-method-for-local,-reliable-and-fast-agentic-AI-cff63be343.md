---
title: "System 1 agents: a method for local, reliable and fast agentic AI"
source: "Hugging Face Forums"
category: "英文社区"
score: 85
published: "2026-11-21T18:41:19+08:00"
link: "https://discuss.huggingface.co/t/system-1-agents-a-method-for-local-reliable-and-fast-agentic-ai/192267"
tags: ["System 1 agents", "MCP", "工具调用"]
---

# System 1 agents: a method for local, reliable and fast agentic AI

新预印本提出不生成文本的System 1本地Agent，1952请求下工具选择准确率97%。

[阅读原文](https://discuss.huggingface.co/t/system-1-agents-a-method-for-local-reliable-and-fast-agentic-ai/192267)

## 内容

Hey all, we just released a methodology to develop local, reliable and fast System 1 agents! ![:rocket:](https://emoji.discourse-cdn.com/apple/rocket.png?v=16 ":rocket:")

What if an AI agent could call tools without writing a single word?

Our new preprint introduces System 1 agents: local AI agents that cannot hallucinate by design, because they never generate text. A deterministic compiler turns each request and the tool’s schema into multiple-choice questions, and a decision model answers them by choosing among options that come only from the request, the schema and the tool catalogue.

We developed six System 1 agents and compared them with nine LLM-based agents on 1,952 requests to 157 medical imaging and biomedical tools from 18 MCP servers:

→ 97.0% correct tool choice, significantly ahead of all local LLM-agent settings  
→ Zero invented values in 10,888 calls, against 5.5–19.7% of LLM-agent calls  
→ Missing information? It asks the user. LLM agents made it up in up to 62.1% of such requests  
→ More accurate and cheaper: 92.9% fully correct at 2.6 s and 0.228 Wh per correct request, against 91.3%, 4.5 s and 0.413 Wh for the best LLM agent  
→ Everything runs on one local GPU, so sensitive data never leave the institution

![:hugs:](https://emoji.discourse-cdn.com/apple/hugs.png?v=16 ":hugs:") Paper page: [Paper page - System 1 agents: a method for local, reliable and fast agentic AI](https://huggingface.co/papers/2611.21053)  
![:laptop:](https://emoji.discourse-cdn.com/apple/laptop.png?v=16 ":laptop:") Code and data: [GitHub - eltzanis/SystemOneAgents: A method to develop System 1 Agents · GitHub](https://github.com/eltzanis/SystemOneAgents)

Feedback and questions are very welcome!

[![SystemOneAgents_logo](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/6/5/65fe92123ee726584bb223dfd57bffee223c960d_2_500x500.jpeg)](https://us1.discourse-cdn.com/hellohellohello/original/3X/6/5/65fe92123ee726584bb223dfd57bffee223c960d.jpeg "SystemOneAgents_logo")

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/system-1-agents-a-method-for-local-reliable-and-fast-agentic-ai/192267)
