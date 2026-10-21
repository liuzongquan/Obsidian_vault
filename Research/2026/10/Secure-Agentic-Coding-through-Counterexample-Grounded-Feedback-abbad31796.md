---
title: "Secure Agentic Coding through Counterexample-Grounded Feedback"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25916"
tags: ["Falcon", "安全代码生成", "反例验证"]
---

# Secure Agentic Coding through Counterexample-Grounded Feedback

论文提出以执行轨迹反例为依据的安全验证框架 Falcon，在安全代码生成基准与 RL 奖励场景中优于静态分析与学习型安全信号。

[阅读原文](https://arxiv.org/abs/2610.25916)

## 内容

arXiv:2610.25916v2 Announce Type: replace-cross
Abstract: As coding models and agent harnesses become more capable, reliable security verification is becoming a central bottleneck. Improving secure code generation requires a signal whose reported progress remains aligned with actual program behavior under optimization; otherwise, an optimizer can improve the signal's verdict without removing the underlying vulnerability. Existing model-based approaches require models to either infer program behavior from source code or specify correct outcomes for adversarial tests, placing substantial reasoning demands on the security signal. We introduce \falcon{}, a counterexample-grounded verification framework that separates attack exploration from behavioral verification and connects them through execution traces of the program under test. In test-time repair, \falcon{} yields substantially stronger held-out functional-security gains than alternative security signals across secure code generation benchmarks, while preserving or improving functionality. As an RL reward, \falcon{} also outperforms static-analysis and learned rewards on held-out functional-security, even when all policies successfully optimize their respective training rewards. Combining \falcon{} with either proxy reward further improves held-out performance, suggesting that execution-grounded feedback can mitigate reward overoptimization while preserving useful guidance from existing security signals.
