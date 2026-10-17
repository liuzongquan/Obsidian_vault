---
title: "Announcing DPoP Support for Google OAuth: Securing Refresh Tokens"
source: "Google Developers Blog"
category: "技术工程"
score: 72
published: ""
link: "https://developers.googleblog.com/announcing-dpop-support-for-google-oauth-securing-refresh-tokens/"
tags: ["Google OAuth", "DPoP", "refresh token"]
---

# Announcing DPoP Support for Google OAuth: Securing Refresh Tokens

Google OAuth 平台支持 DPoP，将刷新令牌绑定到持有者，抵御信息窃取恶意软件和中间人攻击。

[阅读原文](https://developers.googleblog.com/announcing-dpop-support-for-google-oauth-securing-refresh-tokens/)

## 内容

Google OAuth Platform now supports DPoP (Demonstrating Proof-of-Possession) to sender-constrain refresh tokens, neutralizing Infostealer malware and adversary-in-the-middle attacks. By cryptographically binding long-lived refresh tokens while maintaining short-lived access tokens as standard Bearer tokens, developers achieve robust credential security without incurring high-QPS API performance overhead. Additionally, developers integrating multi-agent or Model Context Protocol (MCP) workloads can use Google Cloud Secure Token Service (STS) to handle secure token delegation across agent chains.
