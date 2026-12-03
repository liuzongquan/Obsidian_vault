---
title: "SoK: Trust Boundaries Between Agent Commerce Protocols and Crypto Wallets"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03456"
tags: ["代理商务", "加密钱包", "信任边界"]
---

# SoK: Trust Boundaries Between Agent Commerce Protocols and Crypto Wallets

系统化分析代理商务协议与加密钱包间的信任边界，发现多数支付事实未被绑定。

[阅读原文](https://arxiv.org/abs/2612.03456)

## 内容

arXiv:2612.03456v1 Announce Type: cross
Abstract: When an AI agent pays on a person's behalf, commerce protocols such as Google's Agent Payments Protocol (AP2), the Agentic Commerce Protocol (ACP), Visa's Trusted Agent Protocol (TAP), and Coinbase's x402 carry the purchase approval, which names a merchant and a price. A crypto wallet then signs a stablecoin transfer, which names an address and a token amount. We ask whether any party checks that the two match before money moves. We call a payment fact, such as the payee or the amount, bound when a party with authority states it, each hand-off preserves or checks it, and it cannot change before the transfer; an audit record also needs an independent witness. A fact that fails is unbound, unobserved, stale, or unwitnessed. Across 6 protocol combinations from 41 specification and code files at exact versions, only 4 of 29 fact classifications are bound, and none of the four combinations that carry a payee address binds it. In the AP2 x402 sample, the code library drops the merchant's payee address from the user's mandate; in synthetic checks that stopped before signing, selected provider code prepared a configured address and a fixed amount instead. A prediction recorded before reading the files found that 20 of 22 further x402 scheme files leave the payee to the server. Of 201 literature and incident entries, 139 fit one of the four failures. Local tests with 4096 recipient-gate cases and 3456 model judgments show that deterministic comparison rejects mismatched recipients, while model judges still miss some substitutions even when given the approved payee. We provide a candidate conformance profile of eleven checks.
