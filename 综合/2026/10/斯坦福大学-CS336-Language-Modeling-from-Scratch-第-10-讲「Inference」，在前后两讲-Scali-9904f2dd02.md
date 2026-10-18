---
title: "斯坦福大学 CS336: Language Modeling from Scratch\n\n第 10 讲「Inference」，在前后两讲 Scaling Laws 和 Scaling Laws II ..."
source: "meng shao(@shao__meng)"
category: "综合"
score: 82
published: "2026-10-18T20:59:57+08:00"
link: "https://x.com/shao__meng/status/2111804476671795223"
tags: ["CS336", "推理优化", "KV cache"]
---

# 斯坦福大学 CS336: Language Modeling from Scratch

第 10 讲「Inference」，在前后两讲 Scaling Laws 和 Scaling Laws II ...

博主详解斯坦福CS336第10讲Inference，梳理架构层压缩KV cache、投机采样与连续批处理等推理优化手段。

[阅读原文](https://x.com/shao__meng/status/2111804476671795223)

## 内容

斯坦福大学 CS336: Language Modeling from Scratch  
  
第 10 讲「Inference」，在前后两讲 Scaling Laws 和 Scaling Laws II 之间，[@percyliang](https://x.com/percyliang) 教授用一条完整的数学主线串起从架构、算法到系统的全部优化手段，把 “训练完的模型，如何又快又准地生成响应？” 讲得非常清楚！  
  
Youtube 视频：[youtu.be/EfM546A79aM?si…](https://youtu.be/EfM546A79aM?si=oao0lr6-Zna5IgUR)  
讲义：[cs336.stanford.edu](https://cs336.stanford.edu/)  
  
讲义采用 CS336 特色的“可执行讲义”形式，所有公式都是符号计算（sympy）逐步推导并断言验证的。整讲的逻辑顺序是：自回归 → 无法沿序列并行 → 算术强度低 → memory-bound → 一切优化 = 减少每步搬运的字节数，围绕这个链路展开。  
  
1. 架构层（有损）：GQA/MLA/CLA 降维、局部注意力截断、量化、剪枝蒸馏；全部服务于“把 KV cache 和参数压小，且用评测证明没伤准确率”；  
  
2. 算法层（无损）：投机采样，用“验证快于生成”的不对称性换取精确的免费加速；  
  
3. 系统层：连续批处理、分页、前缀共享、写时复制；操作系统经典思想向 GPU 服务的迁移；  
  
4. 张力贯穿始终：延迟 vs 吞吐（批大小）、速度 vs 准确率（每一项有损技术）、新颖性 vs 可信度（GQA 与 MLA 论文结论的相互打脸）。  
  
Percy 在结尾留下的展望是最本讲有分量的判断：KV cache 本身就是 Transformer 对推理不友好的结构性根源；一个从第一天起就为推理设计的架构（SSM、线性注意力、扩散式非自回归生成）可能是这一领域最大的改进空间。

![Tweet Image](https://pbs.twimg.com/media/HU6i909bcAALLv0.jpg)

![meng shao](https://pbs.twimg.com/profile_images/2009826888072736772/faZAxCvC_normal.jpg)

meng shao@shao\_\_meng

Stanford、CMU 和 MIT 三所顶级大学的 5 门 AI 课程之外，再分享两门更偏理论和基础的课程。  
  
CS336: Language Modeling from Scratch  
 Stanford AI 课程链的顶点实现课，由 Percy Liang 与 Tatsu Hashimoto 联合执教，从零亲手构建一个完整的语言模型。  
CS221: Artificial Intelligence: Principles and Techniques  
 Stanford AI 的本科主干入门课，由 Percy Liang 执教，用统一的数学框架（学习、搜索、MDP、博弈、贝叶斯网络、逻辑）把整个经典 AI 领域走一遍。  
  
这两门课程都来自 Stanford 大学，讲师都有 [@percyliang](https://x.com/percyliang) ([@stanfordnlp](https://x.com/stanfordnlp) 教授，[@togethercompute](https://x.com/togethercompute) 联合创始人）。  
  
CS336 课程地址  
[cs336.stanford.edu](https://cs336.stanford.edu/)[youtube.com/playlist?list=…](https://www.youtube.com/playlist?list=PLoROMvodv4rMqXOcazWaTUHhq-yembLCV)  
  
CS221 课程地址  
[stanford-cs221.github.io/autumn2025/](https://stanford-cs221.github.io/autumn2025/)[youtube.com/playlist?list=…](https://www.youtube.com/playlist?list=PLoROMvodv4rMeDqwS1yFl3j3sR_-MQNEN)

![Tweet Image](https://pbs.twimg.com/media/HSBCHr_boAAZ6h_.jpg)

[🔗 View Quoted Tweet](https://x.com/shao__meng/status/2098750142585438506)

💬1🔄1❤️3👀250📊2
