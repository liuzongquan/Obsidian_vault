---
title: "Beyond Content Safety: Real-Time Monitoring for Reasoning Vulnerabilities in Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.25412"
tags: ["Reasoning Safety Monitor", "CoT轨迹", "推理安全"]
---

# Beyond Content Safety: Real-Time Monitoring for Reasoning Vulnerabilities in Large Language Models

提出推理安全监控器，流式检查CoT中间步骤并定位首个不安全步骤，定位准确率92%，约98%合法推理路径不受打断。

[阅读原文](https://arxiv.org/abs/2603.25412)

## 内容

arXiv:2603.25412v3 Announce Type: replace
Abstract: While large language models (LLMs) increasingly rely on explicit chain-of-thought (CoT) reasoning to solve complex tasks, the reasoning process itself remains vulnerable to both intrinsic failures and adversarial manipulation. Specifically, reasoning trajectories may deviate from the intended task, contain invalid inferences, or exhibit uncontrolled behaviors such as repetition, excessive length, or premature termination. Adversarial attacks can further exploit these weaknesses to hijack inference trajectories or induce denial-of-service conditions through pathological reasoning patterns. To address this, we formalize reasoning safety as a distinct security dimension of CoT reasoning trajectories, characterized by three fundamental properties: task fidelity, inferential validity, and process integrity. Based on these properties, we derive a taxonomy of six unsafe reasoning behaviors. Through a large-scale study of reasoning traces from benign benchmarks and four state-of-the-art reasoning attacks, we find that all six behaviors occur in practice. Building on this taxonomy, we develop the Reasoning Safety Monitor, an external LLM-based streaming verifier that inspects intermediate reasoning steps, localizes the first unsafe step, and interrupts inference upon detection. Extensive evaluations show that our monitor achieves 92% accuracy in localizing the onset of unsafe reasoning, outperforming existing checkers by more than 17 percentage points. In deployment-oriented evaluations, it allows approximately 98% of valid reasoning paths to proceed uninterrupted, reduces reasoning hijacking success rates to below 0.5%, and limits token redundancy under denial-of-service attacks to 0.29$\times$ or less. These results demonstrate that runtime monitoring of reasoning trajectories provides an effective safeguard for the secure deployment of large reasoning models.
