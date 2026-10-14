---
title: "TTT-Parkour: Rapid Test-Time Training for Perceptive Robot Parkour"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.02331"
tags: ["TTT-Parkour", "机器人跑酷", "测试时训练"]
---

# TTT-Parkour: Rapid Test-Time Training for Perceptive Robot Parkour

提出real-to-sim-to-real测试时训练框架，10分钟内为仿人机器人新地形微调策略，实现复杂障碍跑酷。

[阅读原文](https://arxiv.org/abs/2602.02331)

## 内容

arXiv:2602.02331v2 Announce Type: replace-cross
Abstract: Achieving highly dynamic parkour with humanoid robots on complex terrains unseen during the pre-training stage remains a challenge in robotics. Although general locomotion policies demonstrate capabilities across broad terrain distributions, they often struggle with arbitrary and highly challenging environments. To overcome this limitation, we propose a real-to-sim-to-real framework for rapid test-time training (TTT): environment-specific policy fine-tuning in simulation before deployment on a newly encountered terrain. We adopt a two-stage end-to-end learning paradigm: a policy is first pre-trained on diverse procedurally generated terrains, followed by rapid fine-tuning on high-fidelity meshes reconstructed from real-world captures. Specifically, we develop an efficient, feed-forward, and high-fidelity geometry reconstruction pipeline using RGB-D inputs, ensuring both speed and quality during test-time training. We demonstrate that TTT-Parkour empowers humanoid robots to master complex obstacles, including wedges, stakes, boxes, trapezoids, and narrow beams. The entire pipeline, including capture, reconstruction, and test-time training, takes approximately 10 minutes for most tested terrains. Experiments show improved traversal on the tested terrains after fine-tuning, with direct sim-to-real deployment and no further policy updates on the robot.
