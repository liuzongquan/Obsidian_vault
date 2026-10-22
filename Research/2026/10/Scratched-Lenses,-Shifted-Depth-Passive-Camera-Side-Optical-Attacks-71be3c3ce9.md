---
title: "Scratched Lenses, Shifted Depth: Passive Camera-Side Optical Attacks"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.14504"
tags: ["SLASH", "镜头划痕攻击", "单目深度"]
---

# Scratched Lenses, Shifted Depth: Passive Camera-Side Optical Attacks

发现镜头细微划痕与强光源作用产生结构化光学伪影，使单目深度估计误差达32%至36%，并在真实相机上验证。

[阅读原文](https://arxiv.org/abs/2606.14504)

## 内容

arXiv:2606.14504v2 Announce Type: replace
Abstract: Physical adversarial attacks on vision systems are typically studied via scene manipulation, such as adversarial patches or projections. A smaller body of work has examined camera-side manipulations, such as camera stickers and auxiliary optics, which introduce consistent artifacts in the captured image. However, these approaches treat the attack as an image-space perturbation produced by designed transmissive patterns, without explicitly modeling how physical imperfections interact with scene-dependent lighting and optics. In contrast, we identify a distinct and underexplored threat: passive lens-side damage that is persistent yet trigger-conditioned, producing scene-dependent optical artifacts that bias geometric inference. We instantiate this threat through Scratch-induced Lens Adversarial Streak Hijacking (SLASH), a physical-world attack caused by small scratches on a camera lens or protective cover. These scratches interact with bright point-like light sources and specular reflections to generate structured optical artifacts that systematically distort depth cues. We formulate the attack in optical space rather than pixel space, modeling the scratch pattern as a trigger-conditioned optical channel, and using the same scratch pattern across diverse viewing conditions. We evaluate SLASH in both digital and real-world settings on monocular depth estimation and monocular 3D object detection. On the nuScenes dataset, SLASH causes monocular depth models to estimate target vehicles as up to 32% closer to the camera or 36% farther away, with consistent effects extending to monocular 3D object detection. Physical experiments with both acrylic and glass covers confirm that the attack produces substantial depth errors on real camera inputs. These findings reveal a new attack surface in which benign-looking hardware imperfections act as latent, scene-triggered adversarial mechanisms.
