---
title: "eMudhra Intermediate CA Compromise"
source: "Simon Willison's Weblog"
category: "综合"
score: 72
published: "2026-10-21T07:50:25+08:00"
link: "https://simonwillison.net/2026/Oct/20/emudhra-certificates/"
tags: ["eMudhra", "CA私钥泄露", "证书更新"]
---

# eMudhra Intermediate CA Compromise

eMudhra八个中间CA私钥泄露，主流根信任库受影响，各软件需更新证书列表。

[阅读原文](https://simonwillison.net/2026/Oct/20/emudhra-certificates/)

## 内容

**[eMudhra Intermediate CA Compromise](https://emudhra.we-have-a-problem.com)**

This is very, very bad news:
> The private keys of eight eMudhra intermediate CA certificates have been compromised. They chain to roots trusted by the Mozilla, Microsoft, Apple and Chrome root programs and by many downstream trust stores.

Any software that bundles a list of trusted certificates needs to be updated. This site is tracking software updates [via this GitHub repository](https://github.com/galadran/we-have-a-problem.com) - Linux distros need to update their `ca-certificates` packages.

In Python world [uv 0.13.4](https://github.com/astral-sh/uv/releases/tag/0.13.4) and [pip 26.2.2](https://github.com/pypa/pip/releases/tag/26.2.2) and [certifi 2026.10.19](https://github.com/certifi/python-certifi/releases/tag/2026.10.19) have been released with upgraded certificate lists.

Tags: [encryption](https://simonwillison.net/tags/encryption), [https](https://simonwillison.net/tags/https), [pip](https://simonwillison.net/tags/pip), [python](https://simonwillison.net/tags/python), [security](https://simonwillison.net/tags/security), [uv](https://simonwillison.net/tags/uv)
