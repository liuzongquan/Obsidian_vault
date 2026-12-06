---
title: "Could backpropagating through the rollout computation eliminate train–rollout mismatch?"
source: "Hugging Face Forums"
category: "英文社区"
score: 60
published: "2026-12-06T19:30:01+08:00"
link: "https://discuss.huggingface.co/t/could-backpropagating-through-the-rollout-computation-eliminate-train-rollout-mismatch/193217"
tags: ["RL", "train-rollout mismatch", "梯度"]
---

# Could backpropagating through the rollout computation eliminate train–rollout mismatch?

论坛提问：保留rollout计算图直接反传能否消除训练与推理引擎数值不一致问题。

[阅读原文](https://discuss.huggingface.co/t/could-backpropagating-through-the-rollout-computation-eliminate-train-rollout-mismatch/193217)

## 内容

Hi team, I’m learning about LLM RL and have a question motivated by train–rollout numerical inconsistency.

In a typical setup, an inference engine generates responses, and a training engine later recomputes their token log-probabilities to calculate gradients. Even with identical weights and token context, the engines can produce different probabilities because of differences in kernels, precision, or execution order.

Depending on the objective, this discrepancy can distort policy probability ratios and affect clipping before any actual weight update has happened.

**Instead of making two separate forward computations numerically agree, could we use the original rollout computation itself for the training gradient?**

Specifically:

1. Generate responses while retaining the computation graph and necessary intermediate tensors.
2. Evaluate the responses and calculate advantages.
3. Construct the policy loss using the rollout log-probabilities that remain connected to the graph.
4. Backpropagate through that graph and update the weights.

My motivation is primarily **consistency**, rather than saving a forward pass. If generation and the initial gradient calculation use the same forward computation, there would be no separate training recomputation whose probabilities could disagree with the rollout probabilities.

Does this reasoning hold?

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/could-backpropagating-through-the-rollout-computation-eliminate-train-rollout-mismatch/193217)
