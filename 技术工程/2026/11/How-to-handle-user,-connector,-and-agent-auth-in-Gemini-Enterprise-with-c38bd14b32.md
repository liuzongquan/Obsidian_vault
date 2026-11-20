---
title: "How to handle user, connector, and agent auth in Gemini Enterprise with a custom UI"
source: "Google Developers Blog"
category: "技术工程"
score: 72
published: ""
link: "https://developers.googleblog.com/how-to-handle-user-connector-and-agent-auth-in-gemini-enterprise-with-a-custom-ui/"
tags: ["Gemini Enterprise", "3LO认证", "streamAssist"]
---

# How to handle user, connector, and agent auth in Gemini Enterprise with a custom UI

Google介绍在Gemini Enterprise上用自定义UI构建时如何实现用户身份、联邦连接器3LO和ADK智能体按需OAuth三层认证。

[阅读原文](https://developers.googleblog.com/how-to-handle-user-connector-and-agent-auth-in-gemini-enterprise-with-a-custom-ui/)

## 内容

When building a custom enterprise UI on top of Gemini Enterprise's :streamAssist API, developers must manually implement three core authentication layers. These include authenticating users or workloads via Google Identity or Workforce/Workload Identity Federation, managing third-party 3-legged OAuth (3LO) for Federated Connectors through the Keystore, and configuring on-demand per-tool OAuth for custom ADK agents using Vertex AI Agent Engine and GCP Auth Manager.
