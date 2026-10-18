---
title: "Turn your REST APIs into MCP tools with Google Cloud API Gateway"
source: "Google Developers Blog"
category: "技术工程"
score: 75
published: ""
link: "https://developers.googleblog.com/turn-your-rest-apis-into-mcp-tools-with-google-cloud-api-gateway/"
tags: ["MCP", "API Gateway", "REST转MCP"]
---

# Turn your REST APIs into MCP tools with Google Cloud API Gateway

Google Cloud API Gateway成为原生MCP服务器，加注解即可把REST接口转为Agent可调用工具。

[阅读原文](https://developers.googleblog.com/turn-your-rest-apis-into-mcp-tools-with-google-cloud-api-gateway/)

## 内容

Google Cloud API Gateway now acts as a native remote Model Context Protocol (MCP) server, eliminating the need to build and maintain custom middleware to expose REST APIs to AI agents. By simply adding specific annotations (like x-google-api-management.mcp) to existing OpenAPI 3.x specifications, developers can instantly convert standard REST operations into discoverable, agent-ready tools. The gateway automatically transcodes incoming MCP JSON-RPC requests into REST calls, ensuring that your existing authentication, quotas, and logging policies apply seamlessly to agent traffic without requiring new infrastructure.
