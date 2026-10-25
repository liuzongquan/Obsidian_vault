---
title: "Announcing DPoP Support for Google OAuth: Securing Refresh Tokens"
source: "Google Developers Blog"
category: "技术工程"
score: 62
published: ""
link: "https://developers.googleblog.com/announcing-dpop-support-for-google-oauth-securing-refresh-tokens/"
tags: ["Google OAuth", "DPoP", "令牌安全"]
---

# Announcing DPoP Support for Google OAuth: Securing Refresh Tokens

Google OAuth 支持 DPoP 机制，将刷新令牌与持有者绑定以抵御窃取与中间人攻击。

[阅读原文](https://developers.googleblog.com/announcing-dpop-support-for-google-oauth-securing-refresh-tokens/)

## 内容

Google OAuth Platform now supports DPoP (Demonstrating Proof-of-Possession) to sender-constrain refresh tokens, neutralizing Infostealer malware and adversary-in-the-middle attacks. By cryptographically binding long-lived refresh tokens while maintaining short-lived access tokens as standard Bearer tokens, developers achieve robust credential security without incurring high-QPS API performance overhead. Additionally, developers integrating multi-agent or Model Context Protocol (MCP) workloads can use Google Cloud Secure Token Service (STS) to handle secure token delegation across agent chains.
