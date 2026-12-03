---
title: "在几天前，CIRG 就已经发布了对Anthropic格密码研究成果的初步评估。\n\nCIRG由一批领域内知名密码学家组成，目标是评估密码分析新进展、协助负责任披露，并推动密码系统的长期韧性。\n\n这是目前..."
source: "马东锡 NLP(@dongxi_nlp)"
category: "学术研究"
score: 80
published: "2026-12-03T14:16:50+08:00"
link: "https://x.com/dongxi_nlp/status/2128372870816366786"
tags: ["Anthropic", "格密码", "CIRG评估"]
---

# 在几天前，CIRG 就已经发布了对Anthropic格密码研究成果的初步评估。

CIRG由一批领域内知名密码学家组成，目标是评估密码分析新进展、协助负责任披露，并推动密码系统的长期韧性。

这是目前...

KOL 详解 CIRG 对 Anthropic 格密码研究成果的评估：现行 NIST 标准暂无实际威胁，建议继续推进 PQC 迁移。

[阅读原文](https://x.com/dongxi_nlp/status/2128372870816366786)

## 内容

在几天前，CIRG 就已经发布了对Anthropic格密码研究成果的初步评估。  
  
CIRG由一批领域内知名密码学家组成，目标是评估密码分析新进展、协助负责任披露，并推动密码系统的长期韧性。  
  
这是目前公开信息中，对相关AI数学结果最权威的专业回应。  
  
CIRG的核心判断：  
1. 当前NIST标准没有实际威胁。  
2. 明确推荐推进后量子密码（PQC）迁移。  
  
Anthropic分享的结果中，最受关注的是一个针对结构化格（module lattices，包括部分Ring-LWE和Module-LWE变体）的量子准多项式时间算法。  
  
这正是NIST现行后量子标准ML-KEM（Kyber）和ML-DSA（Dilithium）所依赖的数学基础。  
  
将该算法应用到ML-KEM-512、ML-DSA-44等现行参数时，所需计算量远超此前已知的最佳攻击。  
  
此前攻击本身已远超实际可行范围，新攻击被描述为“galactic”（天文级）规模。即使在对攻击者有利的假设下，连2^{1000}量级的量子操作也远低于实际成本。攻击还需要大规模量子计算。  
  
CIRG 预计该攻击在不久的将来可能被改进，关键问题是改进后是否会真正降低破解NIST标准的实际成本。  
  
CIRG明确建议：  
  
继续推进后量子密码（PQC）迁移。当前攻击远未威胁到NIST标准，而拖延只会让系统更长时间依赖那些用更少量子资源就能破解的旧密码（RSA/ECC）。  
  
采用NIST标准时，尽量选择最高安全级别。

![Tweet Image](https://pbs.twimg.com/media/HYl_13nXMAAEjuT.jpg)

![OpenAI](https://pbs.twimg.com/profile_images/1885410181409820672/ztsaR0JW_normal.jpg)

OpenAI@OpenAI

Joint statement from Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle on transition to post-quantum cryptography:  
  
We strongly support the guidance issued by the U.S. government urging organizations to move to the algorithms in the National Institute of Standards and Technology (NIST) Post-Quantum Cryptography (PQC) standards and to accelerate the migration as soon as possible. We are working to support organizations and governments in implementing this change across the internet.  
  
[openai.com/index/joint-st…](https://openai.com/index/joint-statement-post-quantum-cryptography/)

[🔗 View Quoted Tweet](https://x.com/OpenAI/status/2128337212819357795)

💬0🔄0❤️4👀2022📊1
