---
title: "大模型推理服务不停服升级探索 |  vivo 与您相约 KCD 杭州站"
source: "vivo互联网技术"
category: "技术工程"
score: 66
published: "2026-11-25T20:00:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzI4NjY4MTU5Nw==&mid=2247507216&idx=2&sn=88d961db086cd64050e7cb3c08d93753"
tags: ["SGLang P/D", "RBG", "不停服升级"]
---

# 大模型推理服务不停服升级探索 |  vivo 与您相约 KCD 杭州站

vivo将在KCD杭州站分享基于K8s与SGLang P/D分离架构的大模型推理服务平滑升级实践。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzI4NjY4MTU5Nw==&mid=2247507216&idx=2&sn=88d961db086cd64050e7cb3c08d93753)

## 内容

vivo互联网技术 2026-11-25 20:00 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7344c25e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F4g5IMGibSxt4eOMOUm1BEeEnwiaSicpAiaMAe9fthtknAOTBtlMrDuKoNn4kicbzibBa5fGFyRc90BSKP2BDKZbdsTCw%2F0%3Fwx_fmt%3Djpeg)

KCD Hangzhou 2026 将于 11 月 28 日在杭州云谷中心举办。

![活动图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=776b9a24&u=https%3A%2F%2Fmmecoa.qpic.cn%2Fmmecoa_jpg%2FFZVHfpCM8tO0WnzicqcNZicZHDK1ic8XkKUN6ESiaMMQbHyq57JgfWFHuM8GeyWeqXlMdVzkcDClVlvFjJSMkRicZGNoZy6dRBn34oELNibMx2Ak8%2F640%3Fwx_fmt%3Djpeg)

KCD Hangzhou

2026

KCD Hangzhou 2026 将于 11 月 28 日在杭州云谷中心举办。

本次活动围绕 Agent 时代的云原生技术展开交流，设置三个分论坛：Agent 如何在 K8s 上运行、如何用 CNCF 可观测生态保障 AI 系统质量、AI 推理引擎如何与 K8s 调度深度结合。

vivo 将在【AI Infra & LLM Serving — K8s 上的推理引擎与 AI 基础设施】分论坛与大家分享实践经验。

vivo @ KCD Hangzhou 2026 议题

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5a04c70f&u=https%3A%2F%2Fmmecoa.qpic.cn%2Fsz_mmecoa_png%2FFZVHfpCM8tOapQjnNMmqvdXGdRYTpBmNrhe3IEnzwTtkdtD1OmNGvFliaJdQqr1sgBvIOqPKz5sMk4zGRkfab1lusqFXYjUTIAicHVvDuOBvU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

张荣

vivo 互联网 高级软件工程师

**演讲主题：****大模型推理服务不停服升级探索**

随着模型版本、推理引擎及运行配置持续迭代，如何保障新请求正常接入、在途请求完整返回，成为推理服务升级的重要挑战。本议题聚焦 Kubernetes 上的 SGLang P/D 分离架构，分享 RBG（RoleBasedGroup）生命周期钩子与推理网关协同实现平滑升级的实践。

重点介绍新旧版本隔离、流量切换与实例生命周期控制，让旧实例在停止接收新请求、完成已有请求处理及 KV 传输后安全退出，并由经过预热验证的新实例承接流量。同时，讨论蓝绿部署与灰度升级的适用条件，以及旧请求处理超时、新实例启动失败、接流后性能异常时的暂停与回滚策略。

最后结合请求成功率、首 Token 延迟及流式输出停顿等指标验证升级效果，形成可观测、可验证、可回滚的发布流程，兼顾服务质量与资源成本。

**【演讲提纲】：**

1. 大模型推理服务升级挑战
2. vivo 大模型推理服务架构
3. 升级策略选择
4. RBG 和推理网关协同平滑升级
5. 实践总结和演进

**【听众收益】：**

1. 掌握升级策略的选择方法：区分模型、推理引擎、算子与运行参数变更，结合兼容性、GPU 资源预算和回滚要求，判断蓝绿部署与滚动升级的适用场景。
2. 理解 PD 分离架构的升级关键点：掌握推理网关下新旧版本 P/D 实例隔离、定向接流与请求排空的设计思路，避免跨版本配对、在途请求中断和实例过早退出。
3. 明确 KV Cache 的保留与复用边界：理解 HiCache 与独立 Mooncake Store 在升级中的作用，区分缓存写出完成、缓存可复用与请求可恢复，合理安排缓存预热和重算，降低冷启动带来的性能波动。
4. 获得可落地的发布流程设计参考：了解如何通过RBG生命周期管理，串联摘流、排空、缓存写出确认、实例更新、预热和接流，构建可暂停、可观测、可回滚的升级流程。
5. 建立升级效果与成本的评估方法：围绕请求成功率、首 Token 延迟、流式输出连续性、缓存命中率和额外 GPU 占用，制定验收指标，并通过异常演练验证升级与回滚能力。

**【分论坛】**：AI Infra & LLM Serving — K8s 上的推理引擎与 AI 基础设施

**【演讲时间】**：11月28日 16:00-16:30

分论坛 01 议程

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=515f3c91&u=https%3A%2F%2Fmmecoa.qpic.cn%2Fmmecoa_png%2FFZVHfpCM8tO9ZnGOsic8nAVGV4CqqA0YgBMqekiaicDCutcWAYhE5T9BiaUUY3lbsdpRRj8GCaH2gPvb0BpictVk7IxtRsJSV3ww9ARuJ0CXn9lo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=29c933a7&u=https%3A%2F%2Fmmecoa.qpic.cn%2Fmmecoa_png%2FFZVHfpCM8tNETf4IMkSjh0KPLBRjOXdFfA3fuauYicKYClvDOK1MN7nJBs960baq6akO1nzAYKbX32upvNUMWW0xiaMgH1viaNrDpK4ZR4GrQU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

点击查看更多会议日程信息：

[<https://meet.agicamp.com/meet/hangzhou0019>](https://meet.agicamp.com/meet/hangzhou0019)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=4f0b287e&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzI4NjY4MTU5Nw%3D%3D%26mid%3D2247507216%26idx%3D2%26sn%3D88d961db086cd64050e7cb3c08d93753)
