---
title: "Announcing MCP support in Apigee hybrid: agentic tools that run in your own cluster"
source: "Google Developers Blog"
category: "技术工程"
score: 77
published: ""
link: "https://developers.googleblog.com/announcing-mcp-support-in-apigee-hybrid-agentic-tools-that-run-in-your-own-cluster/"
tags: ["Apigee", "MCP支持", "Kubernetes"]
---

# Announcing MCP support in Apigee hybrid: agentic tools that run in your own cluster

Apigee hybrid 1.17.0新增原生MCP支持，让Agent工具执行完全运行在自有Kubernetes集群内。

[阅读原文](https://developers.googleblog.com/announcing-mcp-support-in-apigee-hybrid-agentic-tools-that-run-in-your-own-cluster/)

## 内容

Apigee hybrid 1.17.0 introduces native Model Context Protocol (MCP) support, enabling the MCP data plane to run directly within your own Kubernetes cluster. This architecture ensures that AI agent request traffic and tool execution remain entirely inside your infrastructure while pulling configuration updates from the control plane. Developers can expose OpenAPI 3.0.x specifications as discoverable MCP tools, leverage existing security policies and API products, and trace end-to-end requests using W3C trace context headers.
