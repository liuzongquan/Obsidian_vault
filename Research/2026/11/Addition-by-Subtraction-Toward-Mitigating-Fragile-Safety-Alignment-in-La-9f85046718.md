---
title: "Addition by Subtraction: Toward Mitigating Fragile Safety Alignment in Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06553"
tags: ["安全对齐", "剪枝鲁棒性", "拒绝方向消融"]
---

# Addition by Subtraction: Toward Mitigating Fragile Safety Alignment in Large Language Models

提出Addition by Subtraction，微调中逐步移除安全关键神经元并用偏好优化重建，攻击成功率最多降90%。

[阅读原文](https://arxiv.org/abs/2611.06553)

## 内容

arXiv:2611.06553v1 Announce Type: new
Abstract: Large language models (LLMs) undergo safety alignment to prevent harmful generations, yet they remain vulnerable to jailbreak attacks. Recent work reveals a deeper structural weakness: safety alignment can be highly sparse, such that pruning a small number of safety-critical neurons or ablating a single refusal direction can substantially undermine aligned behavior. In this work, we take the first steps toward strengthening safety alignment such that it is less dependent on sparse model components. We propose Addition by Subtraction, which gradually removes identified safety-critical neurons during finetuning and uses preference optimization to re-establish safety-aligned behavior through other parts of the model. Our results show that the resulting models are substantially more robust to pruning-based attacks. Remarkably, these benefits generalize beyond the white-box attacks motivating our design: Addition by Subtraction improves robustness against other sparsity-based interventions, including refusal-direction ablation, as well as a broad range of black-box jailbreak attacks. The finetuned models also exhibit improved truthfulness while largely preserving general capabilities. Comprehensive experiments across four models from three vendors demonstrate consistent improvements in safety robustness, reducing attack success rates by up to 90% for some attacks.
