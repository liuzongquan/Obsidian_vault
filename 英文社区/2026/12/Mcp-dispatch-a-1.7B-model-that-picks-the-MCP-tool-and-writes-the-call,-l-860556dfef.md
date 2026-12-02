---
title: "Mcp-dispatch: a 1.7B model that picks the MCP tool and writes the call, locally"
source: "Hugging Face Forums"
category: "英文社区"
score: 78
published: "2026-12-02T21:50:25+08:00"
link: "https://discuss.huggingface.co/t/mcp-dispatch-a-1-7b-model-that-picks-the-mcp-tool-and-writes-the-call-locally/193015"
tags: ["mcp-dispatch", "Qwen3-1.7B", "MCP工具调用"]
---

# Mcp-dispatch: a 1.7B model that picks the MCP tool and writes the call, locally

发布基于Qwen3-1.7B的本地模型mcp-dispatch，专选MCP工具并生成合法tools/call，未见工具上严格准确率91.7%。

[阅读原文](https://discuss.huggingface.co/t/mcp-dispatch-a-1-7b-model-that-picks-the-mcp-tool-and-writes-the-call-locally/193015)

## 内容

Tool search narrows hundreds of MCP tools to a shortlist. Then something still has to pick the right one and write a valid `tools/call`. Today that’s usually a cloud model, on every request.

mcp-dispatch does that step on your own machine. Give it a request and up to 5 tools, and it returns one of three things:  
• a JSON-RPC `tools/call`  
• `needs_clarification`, when a required argument is missing (it asks instead of guessing)  
• `{"tool": null}`, when none of the tools can do it

Every output is checked against the tool’s schema before your host sees it. The model never runs anything.

On tools it never saw in training:  
• 91.7% strict accuracy, against 77.1% for Claude Haiku 5.5 and 70.8% for Qwen3-8B  
• asks for missing arguments 94% of the time  
• 0 injected instructions followed  
• with a BM25 search in front: 82.9%, against 71.9% for Haiku  
• with vLLM on an NVIDIA L4: about 0.7 s per request, close to a hosted call

It does one tool call per request, and it can only pick from the shortlist it’s given. It’s built on Qwen3-1.7B and released under Apache-2.0, with the code, the weights and a 198-row public test set.

![:hugs:](https://emoji.discourse-cdn.com/apple/hugs.png?v=16 ":hugs:") Model: [vivekparikh-ideas/mcp-dispatch-qwen3-1.7b · Hugging Face](https://huggingface.co/vivekparikh-ideas/mcp-dispatch-qwen3-1.7b)  
![:bar_chart:](https://emoji.discourse-cdn.com/apple/bar_chart.png?v=16 ":bar_chart:") Test set: vivekparikh-ideas/mcp-dispatch-public-test  
![:laptop:](https://emoji.discourse-cdn.com/apple/laptop.png?v=16 ":laptop:") Code: [GitHub - vivekparikh-ideas/mcp-dispatch: A 1.7B model that turns a request and a shortlist of MCP tools into a valid tools/call, locally. · GitHub](https://github.com/vivekparikh-ideas/mcp-dispatch)

Feedback welcome, especially from anyone running MCP tools at volume.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/mcp-dispatch-a-1-7b-model-that-picks-the-mcp-tool-and-writes-the-call-locally/193015)
