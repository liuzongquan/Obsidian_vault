---
title: "Overcoming a Learning Bottleneck in Impartial Games: A Circuit Complexity Approach"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2411.06403"
tags: ["NIM游戏", "AC0电路", "表示瓶颈"]
---

# Overcoming a Learning Bottleneck in Impartial Games: A Circuit Complexity Approach

用电路复杂度分析NIM博弈学习瓶颈，证明浅层量化网络属AC0类无法计算奇偶性，并给出两帧输入与递归等三条绕开路径。

[阅读原文](https://arxiv.org/abs/2411.06403)

## 内容

arXiv:2411.06403v4 Announce Type: replace
Abstract: Why can neural networks struggle to learn optimal play in a game with a simple, efficient solution algorithm? Motivated by empirical difficulties with parity in impartial games, we use NIM to study a representational bottleneck and three ways around it. We show that a restricted model of shallow, fixed-scale quantised networks lies in $\mathrm{AC}^0$, a circuit class unable to compute parity on arbitrarily large inputs. This prevents optimal single-position play across all board sizes within the model. The obstruction also guides architectural design: two-frame inputs allow restoration from a known zero-nim-sum position; complementary rollout policies reveal the missing invariant; and persistent recurrence accumulates it row by row. Each route retains shallow network components while supplying additional information or processing time. Supervised experiments illustrate the benefits of two-frame restoration and multiple rollout heads; recurrence is a theoretical construction. These results establish representational possibilities, not guarantees of successful training: $\mathrm{AC}^0$ does not characterise practical learnability. Core mathematical results and constructions have been checked in Lean, with classical complexity results as explicit external inputs. The interactive edition and complete Lean sources are available online at https://sr123.github.io/impartial-games-learning-lean/.
