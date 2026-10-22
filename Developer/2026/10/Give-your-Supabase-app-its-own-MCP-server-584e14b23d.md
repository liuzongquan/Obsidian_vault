---
title: "Give your Supabase app its own MCP server"
source: "Supabase Blog"
category: "Developer"
score: 70
published: "2026-10-22T15:00:00+08:00"
link: "https://supabase.com/blog/give-your-supabase-app-its-own-mcp-server"
tags: ["Supabase", "MCP Server", "RLS"]
---

# Give your Supabase app its own MCP server

Supabase官方教程演示为应用搭建专属MCP服务器，工具调用以登录用户身份执行并由现有RLS策略约束。

[阅读原文](https://supabase.com/blog/give-your-supabase-app-its-own-mcp-server)

## 内容

Every tool call runs as the signed-in user, so the RLS you already wrote decides what each agent reaches.
