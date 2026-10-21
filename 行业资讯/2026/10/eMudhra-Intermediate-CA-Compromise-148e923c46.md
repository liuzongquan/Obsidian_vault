---
title: "eMudhra Intermediate CA Compromise"
source: "InfoQ"
category: "行业资讯"
score: 72
published: "2026-10-22T01:30:00+08:00"
link: "https://www.infoq.com/news/2026/10/emudhra-ca-compromise/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
tags: ["eMudhra", "中间CA泄露", "证书伪造"]
---

# eMudhra Intermediate CA Compromise

eMudhra 八个中级 CA 私钥因低熵被泄露，攻击者可伪造任意网站证书，未修复系统仍暴露。

[阅读原文](https://www.infoq.com/news/2026/10/emudhra-ca-compromise/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

## 内容

![](https://res.infoq.com/news/2026/10/emudhra-ca-compromise/en/headerimage/weak-link-1792602361259.jpeg)

Private keys for eight eMudhra intermediate CA certificates have been compromised, allowing attackers to forge certificates for any site. The keys were revealed due to low entropy, not through a known breach. Browsers blocked them using revocation lists, but other software had to remove the emSign ECC G3 root. Unpatched systems remain exposed to forged certificates, including client auth and mTLS.

*By Chris Swan*
