---
title: "Turn your REST APIs into MCP tools with Google Cloud API Gateway"
source: "Google Developers Blog"
category: "技术工程"
score: 76
published: ""
link: "https://developers.googleblog.com/turn-your-rest-apis-into-mcp-tools-with-google-cloud-api-gateway/"
tags: ["API Gateway", "MCP Server", "OpenAPI"]
---

# Turn your REST APIs into MCP tools with Google Cloud API Gateway

Google Cloud API Gateway可作原生远程MCP服务器，通过OpenAPI注解将REST接口转为Agent工具。

[阅读原文](https://developers.googleblog.com/turn-your-rest-apis-into-mcp-tools-with-google-cloud-api-gateway/)

## 内容

Google Cloud API Gateway now acts as a native remote Model Context Protocol (MCP) server, eliminating the need to build and maintain custom middleware to expose REST APIs to AI agents. By simply adding specific annotations (like x-google-api-management.mcp) to existing OpenAPI 3.x specifications, developers can instantly convert standard REST operations into discoverable, agent-ready tools. The gateway automatically transcodes incoming MCP JSON-RPC requests into REST calls, ensuring that your existing authentication, quotas, and logging policies apply seamlessly to agent traffic without requiring new infrastructure.
