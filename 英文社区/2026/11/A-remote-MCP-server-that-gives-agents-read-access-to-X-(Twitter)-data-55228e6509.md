---
title: "A remote MCP server that gives agents read access to X (Twitter) data"
source: "Hugging Face Forums"
category: "英文社区"
score: 70
published: "2026-11-25T13:43:00+08:00"
link: "https://discuss.huggingface.co/t/a-remote-mcp-server-that-gives-agents-read-access-to-x-twitter-data/192518"
tags: ["MCP Server", "XCROP", "X数据"]
---

# A remote MCP server that gives agents read access to X (Twitter) data

XCROP推出远程MCP服务器，提供14个只读工具让Agent查询X数据。

[阅读原文](https://discuss.huggingface.co/t/a-remote-mcp-server-that-gives-agents-read-access-to-x-twitter-data/192518)

## 内容

We are the makers of XCROP, an X/Twitter data API, and we built a remote MCP server on top of its read endpoints so an agent can look things up on X while it works. Posting here in case it is useful for people building agents on Hugging Face tooling, and we would like feedback on the tool design.

The server URL is `https://xcrop.io/api/mcp` (remote over HTTP, nothing to install). It authenticates with an XCROP API key, sent as `Authorization: Bearer xc_live_YOUR_KEY` or as `?key=` on the URL for clients that cannot set headers. The free plan includes 10,000 credits a month. Any agent framework with an MCP client that can talk to a remote HTTP server (smolagents has MCP support, for example) can use it.

It exposes 14 read-only tools: user profile, a user’s posts, search for posts, search for accounts, one post, replies, quotes, reposters, followers, following, a follow check, an interaction check (did account A repost, reply to or quote post B), trending topics and your credit balance. Posting, liking and following are not exposed over MCP. Each call is an ordinary REST request billed in credits, with list sizes capped per call so an agent cannot spend your balance by paging on its own.

The tool list and setup notes for other clients are at [X (Twitter) MCP Server for Claude, ChatGPT and Cursor | XCROP](https://xcrop.io/mcp)

If a tool returns something your model handles badly, tell us in this thread and we will look at the response shape.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/a-remote-mcp-server-that-gives-agents-read-access-to-x-twitter-data/192518)
