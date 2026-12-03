---
title: "冻住 20B 世界动作模型、靠改 Harness 自我改进：生数科技 Motubrain 2.0 开源权重、真机代码与首批数据\n\nMotubrain 2.0 系统由 20B 参数的世界动作模型 Mot..."
source: "meng shao(@shao__meng)"
category: "人工智能"
score: 80
published: "2026-12-03T08:41:22+08:00"
link: "https://x.com/shao__meng/status/2128288450113888275"
tags: ["Motubrain 2.0", "世界动作模型", "RSI"]
---

# 冻住 20B 世界动作模型、靠改 Harness 自我改进：生数科技 Motubrain 2.0 开源权重、真机代码与首批数据

Motubrain 2.0 系统由 20B 参数的世界动作模型 Mot...

生数科技开源 Motubrain 2.0：冻结 20B 世界动作模型，靠修改 Harness 递归自我改进并放出真机数据。

[阅读原文](https://x.com/shao__meng/status/2128288450113888275)

## 内容

冻住 20B 世界动作模型、靠改 Harness 自我改进：生数科技 Motubrain 2.0 开源权重、真机代码与首批数据  
  
Motubrain 2.0 系统由 20B 参数的世界动作模型 Motubrain 2.0-WAM 和可编辑的 Agent 编排框架 Motubrain-Harness 组成。这次集中放出的是多组权重、推理与真机执行代码、首批真机数据和质检算子。官方把核心方法称作 Harness 层的递归自我改进（RSI）：WAM 与高层规划器的权重保持冻结，系统靠修改 Skills、工具和指令，在真机执行反馈中持续提升。  
[motubrain.cn/zh/blog/motubr…](https://www.motubrain.cn/zh/blog/motubrain-2/)  
  
# 冻住模型，改的是 Harness  
  
WAM 根据多视角画面和语言指令，同时预测未来画面并生成动作，视觉骨干来自 Vidu 视频生成模型。训练数据按官方口径约为 200 万小时互联网视频，外加约 50 万小时具身数据，覆盖人类第一视角、UMI 与多本体机器人轨迹。Motubrain-Harness 把高层 VLM 规划器、预训练 WAM、21 项具身工具与 15 项 Skills 组织成闭环：已出现在预训练中、又需要柔顺接触的子任务交给 WAM 零样本执行；精确放置或未见物体交给几何工具；跨房间移动交给导航。每一步结束后重新取画面做视觉验证，未达预期就切换工具或调整方案。  
  
自我改进发生在 Harness 层。一个负责分析日志的 Agent 会归类多台机器人上反复出现的失败，据此修改工具实现、Skills 流程和指令，再部署回真机验证，WAM 权重和高层规划器始终不变。官方提到，在 722 个诊断问题里，有 720 个出现在两台及以上机器人上，因此一次修复往往能推广到整个机群。  
  
# 这次开源了什么  
  
1. 多组检查点：20B 预训练 Base、四步蒸馏 Distill、面向 AgileX PiPER 与 Astribot S1 的适配权重，以及 8.33B 的 Nano-Base 和若干基准评测专用权重，托管在 Hugging Face 的 GensPI/motubrain-20 合集。  
  
2. 推理与真机执行代码：主仓库提供推理实现，并已接入 vLLM-Omni 与 SGLang 主分支（Nano-Base 目前仍走原生后端）；真机部署见配套仓库 RealWorldInference，LeRobot 接入仍在进行中。  
  
3. 首批真机数据：在计划开放的 1,000 小时 Astribot S1 示范中，先放出首批快照，计 36,688 个交互 episode、288.02 小时视频、179 个任务主题，同时提供 MBDF 与 LeRobot v3 两种格式。  
  
4. 质检算子：配套仓库 Motubrain-2.0-Audition 提供 60 项数据质量检查（69 个实现），覆盖结构、对齐、运动与视频质量。  
  
权重、推理代码、真机数据和 Audition 工具均采用 CC BY-NC-SA 4.0，仅限非商业研究，并需署名及以相同协议分享改编成果；视频 VAE、文本编码器和深度编码器等第三方组件另有各自许可。  
  
# 官方测试中的几组结果  
  
在覆盖 13 台机器人、18 项家庭任务、为期 20 天的真机评估中（共 3137 个 episode），已见指令任务引入 Harness 后，成功率由约 22%（独立 WAM 7/32）提升至约 91%（完整系统 29/32）；去掉全部 15 项 Skills 后，桌面任务成功率由 67% 降至 21%。在模型权重不变的前提下，Harness 从 V1 迭代到 V6，十项任务总体成功率由 31/71（44%）升至 45/71（63%），其中移动操作由 3/23 升至 13/23（约提升四倍），中位 episode 时长也从 144 秒增至 487 秒。  
  
基础模型侧，官方称在六项公开仿真基准中五项总体第一、一项第二（评测未引入上层 VLM Agent）。另一组对照显示，在目标机器人数据用量接近时，加入对齐的人类第一视角数据后，四项任务平均零样本成功率从 52.2% 升至 73.4%。官方也提醒，标准环境中表现稳定的版本，遇到光照变化和视觉干扰时仍可能退化。

![Tweet Image](https://pbs.twimg.com/media/HYky9P0aYAAZcqZ.jpg)

💬0🔄0❤️0👀362
