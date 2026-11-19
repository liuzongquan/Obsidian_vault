---
title: "How Path Integral Diffusion Decides a Finite Spin Glass"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11826"
tags: ["扩散理论", "自旋玻璃", "路径积分"]
---

# How Path Integral Diffusion Decides a Finite Spin Glass

证明各向同性路径积分扩散等价于时间变换的高斯随机局部化，并刻画采样轨迹先破缺镜像再进入玻璃态类。

[阅读原文](https://arxiv.org/abs/2611.11826)

## 内容

arXiv:2611.11826v2 Announce Type: replace-cross
Abstract: When an AI diffusion-type generator samples a frustrated spin glass, which macroscopic alternatives does it decide first, and when? We study this for bridge-diffusion models of the Path Integral Diffusion (PID) type started from a point source. We show that every isotropic PID is a time-changed Gaussian stochastic localization, and conversely every signal-to-noise schedule is realized by a PID protocol. What a continuous-time generator decides therefore does not depend on the protocol, which only sets when and at what cost. We describe the generator's state by its partial commitments: the probabilities it assigns, at each moment, to nested classes of configurations fixed by the target. The partial commitments are martingales that move only along class contrasts. Their ensemble average gives the information about each level at an exact rate set by squared magnetization contrasts. In the balanced, effectively binary approximation, a split reaches half of its class information near \gamma=1.044/\lambda\_P, where \lambda\_P is the leading eigenvalue of the parent covariance. The theory is applied to Bethe-lattice and Sherrington--Kirkpatrick (SK) glasses with up to 24 spins. It is observed generically that a trajectory first shifts its weight to one of the two mirror halves of the zero-field measure and then to the glassy classes inside it. These classes appear near the glass transition, keep their identity on cooling and are absent in a ferromagnet on the same graphs. Sparse (Bethe) and dense (SK) glasses differ in how often and how strongly such classes exist, not in how trajectories commit to them. For a generator that takes finitely many steps, the protocol matters through the late, local stage rather than the macroscopic decisions. Sampled posteriors at N=32,64 and small trained denoisers show the same sequence.
