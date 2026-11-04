---
title: "JANUS: Synthesizing Cross-Layer Defenses Against Web Deserialization Attacks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.35532"
tags: ["反序列化攻击", "跨层防御", "红蓝对抗"]
---

# JANUS: Synthesizing Cross-Layer Defenses Against Web Deserialization Attacks

提出红蓝对抗自动合成跨层防御策略，16个漏洞部署中将留出攻击成功率降至6.2%并保留98.4%正常功能。

[阅读原文](https://arxiv.org/abs/2610.35532)

## 内容

arXiv:2610.35532v3 Announce Type: replace-cross
Abstract: Unsafe deserialization turns untrusted data into attacker-controlled execution, and a single vulnerability can admit diverse exploit variants that evade defenses tailored to a known exploit. Existing defenses typically operate at a single enforcement point with limited visibility into the full attack. Combining controls across layers offers complementary protection, but coordinating them to preserve legitimate functionality and adapting them to new variants requires substantial expert effort.
We propose JANUS, a red-blue adversarial framework for automated cross-layer defense synthesis. Starting from a known exploit, \sys iteratively refines deployment-specific policies in an isolated offline environment. A black-box attacker probes the current policy for exploit variants using only externally observable feedback. The defender summarizes each verified variant into its security-relevant effects, uses counterfactual replay to separate complementary coverage from redundant enforcement, and jointly selects and scopes controls across layers. Each candidate policy is validated against accumulated exploits and benign workflows.
We evaluate JANUS on sixteen vulnerability deployments across six Java and PHP applications against gateway, application, system, and cross-layer defenses. JANUS reduces held-out attack success to 6.2%, compared with 18.8-55.0% for the baselines, fully mitigates 13 of 16 deployments, and preserves 98.4% of benign functionality tests at a 6.9% targeted P95 latency increase.
