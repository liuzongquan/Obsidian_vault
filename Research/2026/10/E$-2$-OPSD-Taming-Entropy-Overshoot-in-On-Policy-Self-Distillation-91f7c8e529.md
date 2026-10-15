---
title: "E$^2$-OPSD: Taming Entropy Overshoot in On-Policy Self-Distillation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.05048"
tags: ["E²-OPSD", "熵过冲", "自蒸馏"]
---

# E$^2$-OPSD: Taming Entropy Overshoot in On-Policy Self-Distillation

识别在策略自蒸馏中的熵过冲失效模式并提出E²-OPSD，用示例引导教学与熵感知蒸馏纠正，数学推理mean@16最高提升4.3分。

[阅读原文](https://arxiv.org/abs/2610.05048)

## 内容

arXiv:2610.05048v4 Announce Type: replace-cross
Abstract: On-policy self-distillation (OPSD) provides dense token-level supervision without a second model: one network acts as teacher with the reference solution and as student with only the problem. We identify a specific failure mode of this recipe. During training, student token entropy rises past the teacher's and remains elevated, a pattern we call entropy overshoot. We trace it to both sides of distillation. The reference-conditioned teacher is confident along its answer-directed reasoning path, but this confidence transfers poorly to student-generated prefixes, making its supervision overly tied to answer-specific cues rather than reusable reasoning patterns; meanwhile, the forward KL used by OPSD continually diffuses the student's predictive distribution without pulling it back. We introduce E$^2$-OPSD to address both causes. Exemplar-guided teaching replaces the current answer with a retrieved solved neighboring problem, providing transferable reasoning guidance without revealing the destination and better matching student-reachable states. Entropy-aware distillation uses the student-teacher entropy gap to determine the direction and strength of each token's correction. E$^2$-OPSD improves math reasoning by up to 4.3 points in mean@16 over OPSD, while out-of-domain evaluations show gains over the corresponding base models of up to 4.9 points in mean@16 and 5.5 points in pass@8. Despite these gains, E$^2$-OPSD remains simple, requiring no additional forward passes or networks. Code repo: https://github.com/mf46/E2-OPSD.
