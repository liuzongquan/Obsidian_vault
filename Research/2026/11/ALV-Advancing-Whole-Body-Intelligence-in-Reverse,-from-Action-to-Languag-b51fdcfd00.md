---
title: "ALV: Advancing Whole-Body Intelligence in Reverse, from Action to Language to Vision"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37854"
tags: ["ALV", "人形机器人", "全身智能"]
---

# ALV: Advancing Whole-Body Intelligence in Reverse, from Action to Language to Vision

ALV按动作、语言、视觉顺序渐进构建人形机器人全身智能，先建立可靠运动再引入指令与视觉条件。

[阅读原文](https://arxiv.org/abs/2611.37854)

## 内容

arXiv:2611.37854v1 Announce Type: cross
Abstract: Vision-language-action and world-action models have advanced robotic manipulation by learning from large-scale demonstrations. Yet extending this recipe to humanoids is challenging: whole-body demonstrations are scarce, and imperfect motion can compromise balance. We argue that whole-body intelligence should instead be built from the body up, establishing reliable motor capabilities before introducing language and vision. We present ALV, a progressive framework that learns Action, Language, and Vision in this order. First, we construct an execution-grounded action space from tracker-verified motion. We then train a language-conditioned flow policy that generates and continually reconditions whole-body motion from instructions and proprioception, enabling interactive control as intent changes. Finally, we introduce visual conditioning and post-train the generative backbone on teleoperated demonstrations. Experiments show that ALV generates realistic motions with strong execution robustness across trackers, perturbations, and long horizons, while significantly improving online instruction switching. Furthermore, the learned motion prior enhances subsequent VLA training, achieving first-class performance among humanoid models. ALV offers a bottom-up path toward humanoid whole-body intelligence, where higher-level capabilities build upon reliable motion.
