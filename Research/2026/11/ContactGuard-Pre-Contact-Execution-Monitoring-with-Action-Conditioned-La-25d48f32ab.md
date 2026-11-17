---
title: "ContactGuard: Pre-Contact Execution Monitoring with Action-Conditioned Latent World Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.13438"
tags: ["ContactGuard", "接触前监测", "潜在世界模型"]
---

# ContactGuard: Pre-Contact Execution Monitoring with Action-Conditioned Latent World Models

ContactGuard用动作条件潜在世界模型预测短时后果，在接触前给出中止信号。

[阅读原文](https://arxiv.org/abs/2608.13438)

## 内容

arXiv:2608.13438v2 Announce Type: replace-cross
Abstract: Contact-rich manipulation failures are often detected only after the robot has committed to contact. This is especially limiting in wrist-camera setups: close gripper--object views help observe contact, but a poor approach may already push, miss, slip, or disturb the object before conventional detectors react. We introduce ContactGuard, a pre-contact execution monitor for chunked visuomotor policies. Given the policy's planned action chunk, ContactGuard predicts its short-horizon consequence in latent visual space and aborts if the predicted future latent indicates likely failure. Its latent world model is trained from unlabelled robot trajectories to predict compact multi-view visual embeddings under planned actions, avoiding pixel-level video prediction. A lightweight failure probe is then trained from a small labelled set of pre-contact clips. At deployment, ContactGuard anchors prediction before an imminent contact event, rolls the model forward under the policy's own actions, and verifies the predicted post-contact latent. Across real-world contact-rich manipulation tasks, ContactGuard consistently benefits from action-conditioned latent prediction over current-state and direct-prediction alternatives. Counterfactual action perturbations further show that its failure score responds to the specific action being proposed. We deploy the same frozen monitor online with the visuomotor policy, where it provides a pre-contact abort signal without modifying the underlying policy.
