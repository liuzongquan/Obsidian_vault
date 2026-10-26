---
title: "Announcing MCP support in Apigee hybrid: agentic tools that run in your own cluster"
source: "Google Developers Blog"
category: "技术工程"
score: 72
published: ""
link: "https://developers.googleblog.com/announcing-mcp-support-in-apigee-hybrid-agentic-tools-that-run-in-your-own-cluster/"
tags: ["Apigee hybrid", "MCP", "Kubernetes"]
---

# Announcing MCP support in Apigee hybrid: agentic tools that run in your own cluster

Apigee hybrid 1.17.0 原生支持 MCP，数据面可运行在自有 K8s 集群内，OpenAPI 规范可暴露为 MCP 工具。

[阅读原文](https://developers.googleblog.com/announcing-mcp-support-in-apigee-hybrid-agentic-tools-that-run-in-your-own-cluster/)

## 内容

Apigee hybrid 1.17.0 introduces native Model Context Protocol (MCP) support, enabling the MCP data plane to run directly within your own Kubernetes cluster. This architecture ensures that AI agent request traffic and tool execution remain entirely inside your infrastructure while pulling configuration updates from the control plane. Developers can expose OpenAPI 3.0.x specifications as discoverable MCP tools, leverage existing security policies and API products, and trace end-to-end requests using W3C trace context headers.
