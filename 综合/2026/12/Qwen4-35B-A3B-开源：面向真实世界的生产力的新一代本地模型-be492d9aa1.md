---
title: "Qwen4-35B-A3B 开源：面向真实世界的生产力的新一代本地模型"
source: "魔搭ModelScope社区"
category: "综合"
score: 90
published: "2026-12-04T11:00:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247516462&idx=1&sn=38c985f4d1f7c268badbbabe87a34abd"
tags: ["Qwen4-35B-A3B", "MoE", "1M上下文"]
---

# Qwen4-35B-A3B 开源：面向真实世界的生产力的新一代本地模型

魔搭发布开源权重多模态MoE模型Qwen4-35B-A3B，激活3B参数、原生支持1M token上下文。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247516462&idx=1&sn=38c985f4d1f7c268badbbabe87a34abd)

## 内容

魔搭ModelScope社区 2026-12-04 11:00 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1e67a3f2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fia2awwZLWFZQjRtTBwic5aDZDKzP7hk2J8nL46DicqCEHicwFL997icoONJzYBSZloYVDzAtAAooOicv0x4Fjicj68xdqIHBV6P3O5XG4Dnshia5Pz8%2F0%3Fwx_fmt%3Djpeg)

Qwen4-35B-A3B正式开源：基于混合注意力架构的MoE模型，每token仅激活3B参数却原生支持1M上下文，在软件工程、Agent任务及多模态理解上表现卓越，重新定义本地高效生产力模型新标准！

Qwen 家族新增 Qwen4-35B-A3B，这是一个开源权重的多模态 MoE 模型。Qwen4-35B-A3B 的主模型参数量为 35B，额外配备 20B 的 N-gram Embedding 与 2B 的 MTP 模块，每 token 激活 3B 参数，原生支持 1M Token 上下文。  
自 Qwen3.8-Flash-Next 发布以来，Qwen4 架构凭借出色的推理效率，被社区以各种富有创造力的方式应用于广泛的新场景，尤其是本地化、自托管部署。与此同时，我们持续挖掘这一新一代架构的全部潜力，推出了 Qwen4 系列的旗舰 Qwen4-Max——一个面向长程 Agent 应用、全面优化成本效益的极致稀疏模型。Qwen4-35B-A3B 基于相同的架构与训练技术，将 Qwen 前沿 AI 的最新进展带给更广泛的社区。  
Qwen4-35B-A3B 带来以下重点提升：

* **高效的模型架构设计：基于线性注意力与稀疏注意力的混合架构，Qwen4 在长序列场景下展现出卓越的推理效率——推理更快、缓存占用大幅降低，原生支持 1,000,000 Token 上下文。结合 N-gram Embedding，在不增加计算与加速器显存开销的前提下进一步提升模型质量。**

* **显著增强的长程 Agent 能力：真实世界的生产力场景遍布各行各业。Qwen4 在研发过程中深入知识工作的各类流程，持续扩展模型的知识与能力边界，在需要长期、持续交付的任务场景中取得实质性进展，目标是成为真正胜任的工作助手。Qwen4 在面向视觉与创意产出的代码任务中也表现更强，例如前端开发、3D 建模，以及使用专业软件与工具的游戏开发。**

* **更优的 Token 效率：Qwen4 显著降低任务完成的整体成本。任务所需的交互轮次更少，每一轮中的思考在各推理强度档位下都更加简洁，档位之间的区分也更加清晰。配合架构层面的推理效率增益，任务完成更快、成本更低。**

模型下载：<https://modelscope.cn/models/Qwen/Qwen4-35B-A3B>

**01**

**性能表现**

凭借仅 3B 的激活参数，Qwen4-35B-A3B 在覆盖软件工程、专业工作、Agent 任务与多模态理解的一系列基准上取得了出色的结果：在 DeepSWE v1.1、NL2Repo、AutomationBench-AA、HealthBench Professional 与 VideoIndex 上领先；与参数规模更大的 Qwen3.8-Flash-Next 互有胜负，并在多数基准上超过 Qwen3.8-27B 与 Inkling2 Mini，体现了模型能力与推理成本之间更好的平衡。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9dd866c8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fia2awwZLWFZQNv2RluWQkkMiclPNcmlTFxsOTsn68eg3Uib3jTpeNshmMTc7XvWOTPyN2Yl4muu3RIpiba6WTFibxob3icDOFhfl0mQKxxxXibj2pk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**02**

**技术亮点**

### 模型结构

**Attention：GDN + QSA，高效记忆与精准检索**  
Qwen4-35B-A3B 延续了 Qwen3.8-Flash-Next 先导预览的架构设计，采用 GDN + Attention 的 Hybrid 架构：每四层中三层使用 Gated DeltaNet（GDN），将历史信息持续压缩到固定大小的状态中；另一层保留全局 Attention，负责精确检索全局信息。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7c1bc439&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fia2awwZLWFZSibDfjdiaoK1p4hnUvVIIPIYRHe7NyNXbD6nia6licNNegVzNjUzUwUWVJg1LfMcicMaxicZGOIj2m6cMnaCvrF3VmnKcKt6zgs0ibZ8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**N-gram Embedding**  
Qwen4-35B-A3B 额外配备 20B 参数的 N-gram Embedding（10,000,000 个 bigram/trigram 条目，作用于第 2 层），可以利用相对廉价的磁盘存储替代昂贵的 RAM 或 VRAM，在增加极小计算与显存开销的前提下扩展参数量、提升模型效果。  
**Multi-Token Prediction**  
Qwen4-35B-A3B 配备 1 层 MTP 模块，以多步方式训练，保持训练与推理之间的一致性，从而提升实用场景下 speculative decoding 的接受率，同时也提升主干本身的性能。其中的全注意力层同样被替换为 QSA。  
**Qwen4 Tokenizer**  
随模型权重一并发布的，还有 Qwen4 Tokenizer/Processor 的参考实现。它包含原始 BPE 词表，提供将消息格式化为 token 序列、以及从生成的 token 序列解析消息的方法。该实现额外依赖 `tiktoken`，创建 tokenizer 实例时需要设置 `trust_remote_code=True`  
与以往依赖 Jinja 对话模板的做法不同，Qwen4 将对话协议以代码方式实现：消息渲染由 Python 编码器逐段完成，每一段独立 tokenize。思考内容、工具调用、多模态占位等协议结构使用保留的控制 token，在 ID 层面与普通 token 隔离——即使用户在输入中字面写出控制 token 的字符串，也不可能被编码为真正的控制 token，从结构上防止协议伪造与提示注入。  
Qwen4 Tokenizer 同时提供双向能力：既能将消息格式化为 token 序列，也能把生成的 token 序列解析回思考内容、回答文本与工具调用，为推理引擎和 Agent 框架提供统一的权威实现。同一套编码器还可用于构造微调数据，保证训练与推理的一致性，使 reasoning\_effort、preserve\_thinking 等思考控制行为在不同框架下保持一致。  
对于仍依赖 Jinja 对话模板的生态，Qwen4 在 `tokenizer-compat/` 文件夹中提供了一份兼容模板，用于向后兼容。

**03**

**模型下载与推理**

Qwen4-35B-A3B 已上线魔搭社区，开发者可通过 SGLang、vLLM、TokenSpeed 等推理框架部署；Lite-RT、llama.cpp、mlx-vlm、Ollama、Unsloth 等推理引擎也已支持 Qwen4 架构。

### 模型下载

pip install -U modelscope

modelscope download \

  --model Qwen/Qwen4-35B-A3B \

  --local\_dir ./Qwen4-35B-A3B

### 推理框架

正式部署时建议使用各框架针对 Qwen4-35B-A3B 提供的最新 Recipe，并根据权重精度、GPU 型号与数量选择并行策略：

* SGLang：

  <https://docs.sglang.io/cookbook/autoregressive/Qwen/Qwen4-35B-A3B>

* vLLM：

  <https://recipes.vllm.ai/Qwen/Qwen4-35B-A3B>

* TokenSpeed：

  <https://lightseek.org/tokenspeed/recipes/models#qwen4-35b-a3b>

* Unsloth：

  <https://unsloth.ai/docs/models/qwen4>

* Ollama：

  <https://ollama.com/library/qwen3.8>

### API 使用

Qwen4-35B-A3B 默认运行在思考模式下，会先生成思考内容，再输出最终回答。如需关闭思考内容并直接获取回答，可参考下文的“指令或非思考模式”示例。  
建议使用以下采样参数：

* 思考模式：`temperature=1.0`、`top_p=0.95`、`top_k=20`、`min_p=0.0`、`presence_penalty=0.0`、`repetition_penalty=1.0`

* 指令（非思考）模式：`temperature=0.7`、`top_p=0.80`、`top_k=20`、`min_p=0.0`、`presence_penalty=1.5`、`repetition_penalty=1.0`

不同推理框架对采样参数的支持范围可能不同。在多轮 Agent 任务中，降低推理强度不一定能够缩短任务的总完成时间。虽然单轮响应可能更快，但分析不足也可能导致更多失败与重复尝试，从而增加总体延迟和 Token 消耗。  
Qwen4-35B-A3B 支持通过 `reasoning_effort` 和 `preserve_thinking` 控制思考行为，默认运行在 `reasoning_effort=high` 且开启保留思考的状态。支持的推理强度档位如下：

* `xhigh：适用于最重视质量的复杂任务`

* `high：适用于常规任务（默认）`

* `low：适用于只需少量思考的快速响应`

* `off：完全关闭思考`

`enable_thinking` 开关仍可继续使用，`enable_thinking=False` 等价于 `reasoning_effort=off`。另请注意，即使在非 `off` 档位下，模型也可能判断任务足够简单而直接作答，不产生思考内容。  
Chat Completions API  
Chat Completions API 可以配合多数推理框架使用，也可以通过 Qwen Cloud 调用。开始前，请安装所需依赖，并配置 API Key 和 API Base URL，例如：

pip install -U openai

# Set the following accordingly

export OPENAI\_BASE\_URL="<http://localhost:8000/v1>"

export OPENAI\_API\_KEY="EMPTY"

指令或非思考模式  
Qwen4-35B-A3B 默认会先进行思考再生成回答。通过配置 API 参数，可以让模型直接输出回答而不生成思考内容。例如：

from openai import OpenAI

# Configured by environment variables

client = OpenAI()

messages = [

    {

        "role": "user",

        "content": [

            {

                "type": "image\_url",

                "image\_url": {

                    "url": "<https://qianwen-res.oss-accelerate.aliyuncs.com/Qwen3.5/demo/RealWorld/RealWorld-04.png>"

                }

            },

            {

                "type": "text",

                "text": "Where is this?"

            }

        ]

    }

]

chat\_response = client.chat.completions.create(

    model="Qwen/Qwen4-35B-A3B",

    messages=messages,

    temperature=0.7,

    top\_p=0.8,

    presence\_penalty=1.5,

    extra\_body={

        "top\_k": 20,

        "chat\_template\_kwargs": {"enable\_thinking": False},

    },

)

print("Chat response:", chat\_response)

如果使用 Qwen Cloud API，除修改 `model` 外，请直接使用 `"enable_thinking": False`，而不是 `"chat_template_kwargs": {"enable_thinking": False}`。  
关闭保留思考  
默认情况下，Qwen4-35B-A3B 会保留所有历史消息中的思考块，从而在整段对话中维持完整的推理轨迹。这一行为称为“保留思考”（preserved thinking），有助于在 Agent 场景中维持决策一致性并减少重复推理，同时还能提高 KV Cache 利用率，优化思考模式与非思考模式下的推理效率。  
如果只希望保留最新一条用户消息对应的思考块，可以将 `preserve_thinking` 设置为 `False`：

from openai import OpenAI

# Configured by environment variables

client = OpenAI()

messages = [...]

chat\_response = client.chat.completions.create(

    model="Qwen/Qwen4-35B-A3B",

    messages=messages,

    extra\_body={

        "chat\_template\_kwargs": {"preserve\_thinking": False},

    },

)

print("Chat response:", chat\_response)

如果使用 Qwen Cloud API，除修改 `model` 外，请直接设置 `"preserve_thinking": False`，不要将其包裹在 `chat_template_kwargs` 中。

**04**

**ms-swift 微调**

ms-swift day0 支持了 Qwen4-35B-A3B 模型的微调, ms-swift是魔搭社区官方提供的大模型训练框架，开源地址：<https://github.com/modelscope/ms-swift>  
**环境准备：**

pip install git+<https://github.com/modelscope/ms-swift.git>

pip install git+<https://github.com/modelscope/mcore-bridge.git>

pip install git+<https://github.com/huggingface/transformers.git>

# flash-linear-attention

pip install -U flash-linear-attention --no-build-isolation

pip install -U git+<https://github.com/Dao-AILab/causal-conv1d> --no-build-isolation

# flash-attention

pip install "flash-attn==2.8.3" --no-build-isolation

# deepspeed

pip install deepspeed

megatron 训练的相关环境安装参考文档：<https://swift.readthedocs.io/zh-cn/latest/Megatron-SWIFT/Quick-start.html>  
我们介绍使用 ms-swift 对 Qwen4-35B-A3B 进行自我认知微调，并对微调后模型进行推理。  
自我认知数据集链接：<https://modelscope.cn/datasets/swift/self-cognition>

# 8\*80G

CUDA\_VISIBLE\_DEVICES=0,1,2,3,4,5,6,7 \

NPROC\_PER\_NODE=8 \

megatron sft \

    --model Qwen/Qwen4-35B-A3B \

    --dataset 'swift/self-cognition#500' \

    --model\_name swift-robot\

    --model\_author swift \

    --tuner\_type lora \

    --lora\_rank 8 \

    --lora\_alpha 32 \

    --target\_modules in\_proj out\_proj linear\_proj linear\_qkv \

    --tensor\_model\_parallel\_size 2 \

    --expert\_model\_parallel\_size 4 \

    --expert\_tensor\_parallel\_size 1 \

    --pipeline\_model\_parallel\_size 2 \

    --decoder\_first\_pipeline\_num\_layers 12 \

    --sequence\_parallel true \

    --context\_parallel\_size 1 \

    --moe\_grouped\_gemm true \

    --moe\_permute\_fusion true \

    --moe\_aux\_loss\_coeff 1e-3 \

    --micro\_batch\_size 1 \

    --global\_batch\_size 8 \

    --recompute\_granularity full \

    --recompute\_method uniform \

    --recompute\_num\_layers 1 \

    --num\_train\_epochs 3 \

    --finetune true \

    --cross\_entropy\_loss\_fusion true \

    --lr 1e-4 \

    --lr\_warmup\_fraction 0.05 \

    --min\_lr 1e-5 \

    --max\_length 2048 \

    --split\_dataset\_ratio 0.01 \

    --eval\_steps 1000 \

    --save\_steps 50 \

    --save\_safetensors true \

    --merge\_lora true \

    --use\_precision\_aware\_optimizer true \

    --no\_save\_optim true \

    --no\_save\_rng true \

    --attention\_backend auto \

    --padding\_free false \

    --vit\_attn\_impl sdpa \

    --dataloader\_num\_workers 4 \

    --dataset\_num\_proc 4 \

    --load\_from\_cache\_file true \

    --logging\_steps 1 \

命令行参数含义及更多参数参考文档 <https://swift.readthedocs.io/zh-cn/latest/Megatron-SWIFT/Command-line-parameters.html>  
对验证集进行推理：

CUDA\_VISIBLE\_DEVICES=0,1,2,3,4,5,6,7 \

  swift infer \

  --adapters output/vx-xxx/checkpoint-xxx-merged \

  --infer\_backend vllm \

  --stream true \

  --load\_data\_args true \

  --enable\_thinking false \

  --vllm\_tensor\_parallel\_size 8

如果您需要自定义数据集微调模型，你可以将数据准备成以下格式：

{"messages": [{"role": "user", "content": "What is the capital of Zhejiang?"}, {"role": "assistant", "content": "The capital of Zhejiang is Hangzhou."}]}

{"messages": [{"role": "user", "content": "浙江的省会在哪？"}, {"role": "assistant", "content": "浙江的省会在杭州。"}]}

更多自定义数据格式参考文档 <https://swift.readthedocs.io/zh-cn/latest/Customization/Custom-dataset.html>  
推送微调后的模型到ModelScope：

swift export \    

  --adapters output/vx-xxx/checkpoint-xxx \

  --push\_to\_hub true \

  --hub\_model\_id '<your-model-id>' \

  --hub\_token '<your-sdk-token>'

点击阅读原文，即可跳转模型链接~

---

👇 2026魔搭开发者大会

与全球主流开源模型、AI 工具的核心作者面对面

即刻报名

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=7846d6f6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZTrq0PLqoibxzCJUCzsLQ6K7TPiaibRpCMraZQ0Tps4kS1BAegxe4ibXxTChp2EqSy0ZTicpibjyODQbfJQnBdibqfNfgfLkB6ITrtsqk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D6)

[阅读原文](https://modelscope.cn/models/Qwen/Qwen4-35B-A3B)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=d2435212&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk3NTc1NTU0Mw%3D%3D%26mid%3D2247516462%26idx%3D1%26sn%3D38c985f4d1f7c268badbbabe87a34abd)
