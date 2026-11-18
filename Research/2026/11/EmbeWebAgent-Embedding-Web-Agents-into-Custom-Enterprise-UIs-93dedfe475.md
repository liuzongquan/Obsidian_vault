---
title: "EmbeWebAgent: Embedding Web Agents into Custom Enterprise UIs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.14865"
tags: ["EmbeWebAgent", "企业UI", "Web Agent"]
---

# EmbeWebAgent: Embedding Web Agents into Custom Enterprise UIs

提出EmbeWebAgent，通过前端钩子把Web Agent嵌入企业UI并支持混合粒度动作。

[阅读原文](https://arxiv.org/abs/2602.14865)

## 内容

arXiv:2602.14865v2 Announce Type: replace
Abstract: Most web agents operate at the human interface level, observing screenshots or raw DOM trees without application-level access, which limits robustness and action expressiveness. In enterprise settings, however, explicit control of both the frontend and backend is available. We present EmbeWebAgent, a framework for embedding agents directly into existing UIs using lightweight frontend hooks (curated ARIA and URL-based observations, and a per-page function registry exposed via a WebSocket) and a reusable backend workflow that performs reasoning and takes actions. EmbeWebAgent is stack-agnostic (e.g., React or Angular), supports mixed-granularity actions ranging from GUI primitives to higher-level composites, and orchestrates navigation, manipulation, and domain-specific analytics via MCP tools. Our demo shows minimal retrofitting effort and multi-step behaviors grounded in a live UI setting. Demo Video: https://youtu.be/Cy06Ljee1JQ
