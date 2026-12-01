---
title: "Probabilistic Pyramidal Optical Flow via Iterated Extended Kalman Filtering over Image Resolutions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39873"
tags: ["概率光流", "IEKF", "不确定性"]
---

# Probabilistic Pyramidal Optical Flow via Iterated Extended Kalman Filtering over Image Resolutions

提出将Lucas-Kanade和Farnebäck嵌入改进IEKF，得到概率光流PLK与PFB，在MPI-Sintel和KITTI-2015降低端点与F1误差。

[阅读原文](https://arxiv.org/abs/2611.39873)

## 内容

arXiv:2611.39873v1 Announce Type: new
Abstract: Accurate motion perception and interpretation are central components of modern computer vision systems, with applications throughout science and engineering. Optical flow estimation is the mathematical computation of motion fields from sequential pairs of images in a video. Classical algorithms give deterministic point estimates, while deep learning models capable of uncertainty-aware estimation are data-intensive black boxes. The domain of structurally transparent probabilistic optical flow methods remains underdeveloped. We discuss two popular pyramidal optical flow algorithms---Lucas-Kanade and Farneb\"ack---and recognize that their recursion across image resolution levels parallels the recursion of the iterated extended Kalman filter (IEKF) traditionally across timesteps. We embed these algorithms within a modified IEKF to produce two novel probabilistic optical flow algorithms---Probabilistic Lucas-Kanade (PLK) and Probabilistic Farneb\"ack (PFB). For each of these, we develop three variants tailored to different assumptions; their respective measurement models are constructed using zeroth-order intensity constancy, first-order gradient constancy, and a combined formulation. We discuss an adaptive noise covariance estimation heuristic using measurement residuals for outlier and occlusion rejection. We evaluate our algorithms on the MPI-Sintel and KITTI-2015 benchmark datasets, and achieve substantial endpoint and F1 error reductions over classical baselines. Our methods also natively produce full flow covariance matrices, providing a geometrically interpretable quantification of estimation confidence and spatial conditioning.
