---
title: "Injecting Falsehoods: Adversarial Man-in-the-Middle Attacks Undermining Factual Recall in LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.05919"
tags: ["提示注入", "中间人攻击", "不确定性"]
---

# Injecting Falsehoods: Adversarial Man-in-the-Middle Attacks Undermining Factual Recall in LLMs

提出Xmera框架评估LLM事实记忆的中间人提示注入攻击，并用不确定性分类器检测。

[阅读原文](https://arxiv.org/abs/2511.05919)

## 内容

arXiv:2511.05919v4 Announce Type: replace-cross
Abstract: LLMs are now an integral part of information retrieval. As such, their role as question-answering chatbots raises significant concerns due to their demonstrated vulnerability to adversarial man-in-the-middle (MitM) attacks. Here, we propose our fundamental attack evaluation on LLM factual memory under prompt injection via Xmera, our factual MitM framework. By perturbing the input to "victim" LLMs across three closed-book, fact-based QA settings, we undermine the correctness of their responses and assess the uncertainty in their generation process. We show how trivial instruction-based attacks achieve the highest success rate (up to ~85.3%) while simultaneously exhibiting high uncertainty in incorrectly answered questions. To provide a simple defense mechanism against Xmera, we train Random Forest classifiers on the response uncertainty levels to distinguish between unattacked queries and queries attacked by a specific Xmera attack (average AUC of up to ~95%), while detecting attacks in general remains challenging. We believe that signaling users to be cautious about the answers they receive from black-box and potentially corrupt LLMs is a first checkpoint toward user cyberspace safety.
