---
title: "上海创智学院开源Nex-N2.6！更省 Token、更强电脑操控能力，Agent 长程体验全新升级"
source: "魔搭ModelScope社区"
category: "综合"
score: 86
published: "2026-11-11T20:12:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247515638&idx=1&sn=9ccc22ec20a46d9165041649f5a5e19e"
tags: ["Nex-N2.6", "OSWorld 83分", "321B FP8"]
---

# 上海创智学院开源Nex-N2.6！更省 Token、更强电脑操控能力，Agent 长程体验全新升级

上海创智学院开源Nex-N2.6能动性模型，推理复读率降90%、OSWorld达83分，开放256K上下文API并开源321B FP8权重。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247515638&idx=1&sn=9ccc22ec20a46d9165041649f5a5e19e)

## 内容

魔搭ModelScope社区 2026-11-11 20:12 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ee2f3626&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fia2awwZLWFZSmjEI5uVribcdqDrHsjsVIAkPWNFibK8aFJY8ic8aqkLkMAEibTeYBMjIMxVAbtkOJtdtdJfrqfV7cqnlkspSMCBCVibzKPypqbS0s%2F0%3Fwx_fmt%3Djpeg)

上海创智学院开源Nex-N2.6能动性模型，推理复读率降低90%、跨框架工具调用精准率达100%，OSWorld电脑操作评测达83分跻身第一梯队，实现更省Token、更强长程任务稳定性的Agent能力升级。

2026 年 9 月，上海创智学院开源发布了 Nex-N2.5 系列。作为主打“所见即行动”的能动性模型（Agentic Model），N2.5 系列突破了传统文本对话的边界，现了直接看屏幕、操作真实电脑界面的工程化能力，一经发布便登上 OpenRouter 热门模型榜首。  
在 N2.5 收到社区的热烈反馈后，团队专门针对模型电脑操作能力（CUA）和工具调用能力进行精细化打磨，现正式推出了 **Nex-N2.6**。在长任务执行上，**Nex-N2.6**相比N2.5推理复读率降低 90%、大幅降低 Token 消耗；  
在跨框架适配上，实现了跨 Harness 零误调的突破，能力与 GPT-6-Sol 相当。Nex 系列模型在长程任务的工业级交付能力上，迈出了坚实的一步。  
目前，Nex-N2.6 已正式开放 256K 上下文窗口的 API 调用，并同步开源 321B 参数的 FP8 量化权重，欢迎体验！

> 开源地址：
>
> ModelScope：
>
> <https://www.modelscope.cn/models/nex-agi/Nex-N2.6>
>
> Github：
>
> <https://github.com/sii-nex/Nex-N2.6>
>
> OpenRouter：
>
> <https://openrouter.ai/nex-agi/nex-n2.6>
>
> MOSS开放平台：
>
> <https://platform.moss.cn/docs/models/nex-n2-6>

**更低 Token 消耗，更稳定的长程交付：已知故障重复发生率下降 90%**

为了客观评估的**Nex-N2.6**模型的升级能力，团队整理了 698 条内部团队与合作伙伴团队使用中沉淀的Badcase ，构建了内部“重复问题 Bench”。  
测试采用了长轨迹故障断点重放（Checkpoint Replay）机制：完全冻结上一代模型发生报错或卡死前的历史上下文与工具返回结果，让 Nex-N2.6从同一个故障断点接续生成下一次响应。  
这种严格控制单一变量的断点重放方法，排除了从头重跑时的路径选择随机性，是验证 Agent 故障修复效果的权威工程标尺。相较 N2.5-Pro，Nex-N2.6 的推理复读触发率相对下降 90%（16.0% 降至 1.6%），整体调用未循环率97.8%。  
升级后的**Nex-N2.6**模型，执行长任务不再“原地打转”，不仅避免了无效思考带来的 Token 资源浪费，更大幅提升了端到端任务的成功率。

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| 评测指标 | N2.5-mini | N2.5-Pro | GLM-5.3-Flash | N2.6 |
| 推理复读触发率 | 20.2% | 16.0% | 6.0% | 1.6% |
| 整体调用未循环率 | 86.2% | 91.0% | 96.2% | 97.8% |

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=45fc677e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZRESCCiaib2icYEeqCbetkfFpI64m7v2xo9FiaJB8QglAMoyZRGdBmibicOQnvibmYe2tpddcyQmzOK0hRQS2MHpeeKyItiaPjoVNuKzx4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Harness 跨框架适配：100% 清单内工具精准匹配，与 GPT-6-Sol 相当**

在实际开发中，个人或团队往往需要频繁在不同的 Harness、运行框架或环境之间切换。Harness 负责向模型声明当前可用的工具清单。举个例子，历史对话记录了旧框架的工具名称，而新框架名称不一致（如 read\\_file 与 open\\_file 的细微差别），模型就极易报错。  
团队保留了 956 条真实上下文进行测试，无论开发者使用的是 Claude Code、Codex、Cursor 还是自研的 Harness，在实际发起工具调用的响应中，Nex-N2.6 实现了 100.00% 的清单内精准匹配，与 GPT-6-Sol 相当。  
这表明模型有效摆脱了对特定训练环境的过拟合，在不同 Harness 之间做到了真正丝滑切换、即插即用。

|  |  |  |
| --- | --- | --- |
| 模型 | 有效工具选择率（整体） | 有效工具选择率（有工具调用时） |
| N2.5-mini | 81.53% | 79.95% |
| N2.5-Pro | 82.22% | 80.56% |
| GLM-5.3-Flash | 85.25% | 84.11% |
| N2.6 | 100.00% | 100.00% |
| GPT-6-Sol（参照） | 100.00% | 100.00% |

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=415f8fc2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fia2awwZLWFZTXuy1PEG8neA9oicGm4cibKB8u5ggP413chdOslhjuAoXK5SRMKy0siboGOa3ibf13vY8ibloK0iaCbVyAQh9p1hACHye4gE1C247GI%2F640%3Fwx_fmt%3Djpeg)

**更强的电脑操作能力：OSWorld大幅提升，CUA跻身一梯队**

Nex-N2.6 展现出顶级的全栈电脑操控能力：其在桌面图形界面评测 OSWorld 得分达到 83.0 分（较底座提升 5.0 分，远超 DeepSeek-V4.1-Flash），成功跻身第一梯队；  
同时在纯命令行评测 Terminal-Bench 2.1 中取得 84.1 分，无损保留了底座的自动化运维功力。实测表明，新版本的后训练配方在大幅解决长任务“思考打转”与“跨框架过拟合”两大工程痛点的同时，不仅没有牺牲通用性能，更实现了电脑操控能力的定向突破。

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| 团队报告的基准得分 | GLM-5.3-Flash | DeepSeek-V4.1-Flash | N2.5-Pro | N2.6 |
| OSWorld（电脑操作） | 78.0 | 71.7 | 82.2 | 83.0 |
| Terminal-Bench 2.1（终端） | 84.3 | 82.7 | 82.7 | 84.1 |
| AutomationBench（自动化） | 48.8 | 54.8 | 44.2 | 45.7 |

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=165d8559&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fia2awwZLWFZRxVibnSd9ib3iaX6cPXfPibvyiaPXbiaY7pzXdvSrUk6x8XUT33FfEZEFUUeasPwIyejaetTU1005QEwNJPnT9A1VwOibTmrPOW8RA4E%2F640%3Fwx_fmt%3Djpeg)

**本地部署与推理**

Nex-N2.6 可使用支持 GLM-5.3-Flash 的 SGLang 部署，并根据硬件选择 FP8 兼容配置。

### 模型权重下载

modelscope download --model nex-agi/Nex-N2.6 --local\_dir nex-agi/Nex-N2.6

### 安装推理环境

拉取官方镜像：

docker pull lmsysorg/sglang:latest

### 启动 SGLang 服务

将本地模型目录只读挂载到容器，并将服务模型名设为 `Nex-N2.6`：

export MODEL\_DIR="nex-agi/Nex-N2.6"

docker run --gpus all --shm-size 32g \

  -p 127.0.0.1:8000:8000 \

  --mount "type=bind,src=$MODEL\_DIR,dst=/model,readonly" \

  --entrypoint python3 lmsysorg/sglang:latest \

  -m sglang.launch\_server \

  --model-path /model \

  --tokenizer-path /model \

  --served-model-name Nex-N2.6 \

  --tp-size 8 \

  --ep-size 8 \

  --dsa-prefill-backend tilelang \

  --dsa-decode-backend tilelang \

  --kv-cache-dtype bfloat16 \

  --moe-runner-backend deep\_gemm \

  --reasoning-parser glm45 \

  --tool-call-parser glm47 \

  --host 0.0.0.0 \

  --port 8000

### 文本推理

服务就绪后，通过 Chat Completions 接口调用。下面沿用模型 README 的回文函数示例，并开启流式输出：

curl -N <http://127.0.0.1:8000/v1/chat/completions> \

  -H 'Content-Type: application/json' \

  -d '{

    "model": "Nex-N2.6",

    "messages": [

      {

        "role": "user",

        "content": "Write a Python function that checks whether a string is a palindrome."

      }

    ],

    "reasoning\_effort": "max",

    "max\_tokens": 8192,

    "stream": true

  }'

### 图像输入与工具调用

图像请求使用多模态内容块。下面的图片地址需要替换为推理服务能够访问的实际图片地址：

curl <http://127.0.0.1:8000/v1/chat/completions> \

  -H 'Content-Type: application/json' \

  -d '{

    "model": "Nex-N2.6",

    "messages": [

      {

        "role": "user",

        "content": [

          {"type": "text", "text": "Describe the interface and identify the available controls."},

          {

            "type": "image\_url",

            "image\_url": {"url": "<https://example.com/screenshot.png>"}

          }

        ]

      }

    ],

    "reasoning\_effort": "max",

    "max\_tokens": 4096

  }'

**写在最后**

Nex 系列一直围绕能动性模型（Agentic Model）展开研发：2025 年 11 月，Nex-N1 基于 DeepSeek-V3.1、Qwen3 等开源底座进行后训练，强化代码开发与工具调用能力，同时开源了 NexAU、NexGAP、NexRL 等配套基础设施。  
2026 年 6 月，Nex-N2 引入 Agentic Thinking 按需推理范式，在 SWE-bench Verified 上取得 80.8 的成绩。  
2026 年 9 月，Nex-N2.5 将能力从文本交互拓展到屏幕理解与真实电脑界面操作，支持 FreeCAD、Blender 等自动化工作流。此次发布的 Nex-N2.6 则进一步聚焦工业级长任务执行中的稳定性问题，实现推理复读率相对降低 90%，并在跨 Harness 测试中未出现误调用。  
从代码开发、工具调用到电脑操作，再到长任务的稳定执行，Nex 系列的迭代逐步深入实际工程场景，团队也将继续围绕这些需求推进开源 Agentic Model 的研发。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=52885ad4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZR9muFOgyHUS7T6GaicPGdKqYrNgPicQHr1fPGG71KRAfsag1eUAoOjjChnp3gDRb7llY9AZGQFKUpoQkofIxvzRgTWVkVrgpHFo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

点击阅读原文，即可跳转模型链接~

---

```
```
👇点击关注ModelScope公众号获取

更多技术信息~
```
```

[阅读原文](https://www.modelscope.cn/models/nex-agi/Nex-N2.6)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=1d2a6141&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk3NTc1NTU0Mw%3D%3D%26mid%3D2247515638%26idx%3D1%26sn%3D9ccc22ec20a46d9165041649f5a5e19e)
