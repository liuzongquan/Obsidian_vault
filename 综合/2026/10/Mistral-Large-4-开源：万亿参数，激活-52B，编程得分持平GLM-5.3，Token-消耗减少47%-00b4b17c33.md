---
title: "Mistral Large 4 开源：万亿参数，激活 52B，编程得分持平GLM-5.3，Token 消耗减少47%"
source: "魔搭ModelScope社区"
category: "综合"
score: 81
published: "2026-10-30T18:30:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247515185&idx=1&sn=4250de4785687f0d0a817eb9ee0de5e8"
tags: ["Mistral Large 4", "万亿参数MoE", "Token省47%"]
---

# Mistral Large 4 开源：万亿参数，激活 52B，编程得分持平GLM-5.3，Token 消耗减少47%

魔搭社区详解Mistral Large 4开源：万亿参数MoE、激活52B，编程任务Token消耗减少47%。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247515185&idx=1&sn=4250de4785687f0d0a817eb9ee0de5e8)

## 内容

魔搭ModelScope社区 2026-10-30 18:30 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=219433f3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fia2awwZLWFZTzUph66Rxz50WBWQqPv8oicJqverLXjiaz11YrQga3IadUicy5MbT8k2PIYKo2JZHbqeicWFbzDzgg9z8sLYKhoR8gdU3Whr74hlo%2F0%3Fwx_fmt%3Djpeg)

Mistral 开源万亿参数 Large 4；DiffuSpace 发布 Clover-35B 扩散模型；NVIDIA 推出 Nemotron 3.5 语音模型；守扣科技 OXR-1.0 与面壁 MiniCPM-OCR 刷新文档解析 SOTA。

Mistral 发布旗舰模型 Mistral Large 4（Le Chonk）的改进版本并开放模型权重。这是一款拥有 1 万亿参数的原生多模态 MoE 模型，统一指令遵循、推理与智能体能力，原生支持 160 多种语言。  
在公开预览版的反馈基础上，Mistral 通过额外三周强化学习，进一步提升了模型的编程、防御性网络安全和企业工作流表现。其中，在 Artificial Analysis 编程智能体评测中，模型取得与 GLM-5.3 基本持平的得分，同时每项任务平均 Token 消耗减少47%。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3438e130&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZTy5IcAOZ2iaOxBiafeNF5wPPYhf97tYAxn9icGj8ILibLJLrLY0xug5bAmficVoAdHkibRq5PqXvibZrbN6nibsWKFyJVdvXVfGJXu0Os%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

### 开源地址：

* 模型权重： 

  <https://modelscope.cn/collections/mistralai/Mistral-Large-4>
* 技术博客： 

  <https://mistral.ai/news/mistral-large-4-oss/>

**01**

**性能评测：编程、网络安全与企业工作流**

Mistral Large 4 的升级集中体现在编程任务的性能与 Token 效率、防御性网络安全，以及金融、网页浏览和智能体安全等工作流。

### 编程能力与 Token 效率

Cognition 的私有基准 FrontierCode 2.0 评估端到端代码质量，以及代码仓库维护者是否愿意合并智能体提交的修改。Mistral Large 4 以 19.7% 的得分在该次对比中领先：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fe7eebdf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fia2awwZLWFZQjIA2KpZ4QW9mKI2UQvRSQdziczrQupqDFdxIo0HqB6qIIxY8ZeMGnghp8u9ylOySEzeq4k6FqzzZ8fo6exUaTSSwxj4XglB0k%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这一提升也延伸到了终端编程工作流。在 Terminal-Bench 4.0 上，模型得分达到 41%，比公开预览版提高 13 个百分点，领先参评的其他开放权重模型，同时输出 Token 数减少 30%：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=171563a8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fia2awwZLWFZS11uapiaMfk9d5UhC2S7ibGKgCbAA03pNXy8Ee7fNIpibqawKoU6Jdf5ErEf9UfaNQnG9TK38bmtA6YwllBSdQeXFibZHOfiawm4ME%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

在 Surge Code 成对盲测中，评估者相比 GLM-5.3、Kimi K3 和 DeepSeek V4.1 Flash，更偏好 Mistral Large 4 的代码回答。在参与评估的模型中，其排名仅次于 Claude Opus 5.5：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1f9da829&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZTyL3c5khNgHgVbSvRwNT8SLvqPXP3ibuib4QKIuXyj6f3HTu8T6Zmlf0J6eNJkE2FRp4jgw9a6zyt2CzGMCPmUI2yQgpkXxo1LE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

### 防御性网络安全与安全护栏

Artificial Analysis Cyber Index 评估模型发现代码库漏洞、复现并验证漏洞，以及在不破坏现有功能的前提下修补漏洞的能力。Mistral Large 4 在该指数上得分为 51%：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=76edaa2f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fia2awwZLWFZQQybSAd4kXGNoaFqqq5dWcicOYMrxzRquia1eeRS4tFlX6AAeGbE6GqNJ4ZdkHtd3b5S4JemR94HRUWLgcdQajTT6DGvdPibUkfM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

模型的安全护栏同时针对防御性任务与恶意网络请求进行区分。在JailbreakBench、StrongREJECT 和 AgentHarm 的网络安全相关提示词上，恶意请求平均拒绝率达到 96.6%：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6f87a738&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZQMGgKOxQ4MBpicLvOLfibpf3kpfjUIXNgwgkOGovaOmuvb7Oia1mSnnoYog1znSkiaNCvrbvcPNrCZwwVH10a1icFsBxAmxwBF9OE8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Mistral 也报告，实际使用中仍观察到模型可能增强真实攻击能力的风险，并将据此继续调整安全护栏。

### 金融、网页浏览与智能体安全

在金融与会计工作流中，模型提升了电子表格创建与编辑能力，FinWorkBench（Finch）得分达到 73.3%，在开放模型中仅次于 Kimi K3：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4a5b2b23&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZT7zqE0thz8QdVXRqNapYJtzldARicHuFekxx9ibmcib5D94wum8JiaBcbgGvCIibLwqicPqFA0kPne20VgEj0ovL6yFSU03V7fxnNDU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

在网页浏览任务上，强化学习将 BrowseComp 得分从监督微调阶段的 75% 提升至 84.5%，超过该次对比中的 GLM-5.3 和 DeepSeek Flash 4.1 1017 等模型：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=497bead4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fia2awwZLWFZQMPDtbibkDkBNF2UDZeL4lxfMJE5TwcTLY4OqvCcGQVjTcKvW0fFqw5qrQW6b9xcxiaiarDTfeoPibNGnguJ2PibLL9znvX3G7njAw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

针对系统提示词窃取、恶意代码注入等威胁，模型在 B3 Agent Security Benchmark 上的攻击抵抗率达到 97.1%，高于预览版的 93.3%：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2798092e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZQXZzPSLCEvicITszTjKZ4QsDq9qycEmI52jCOcAF5En1zLfWR111OmRGv2m7G8UoZ8J73uxbY3q1CKqicnd68yIqcCtx2FMNLK4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**02**

**实际任务：漏洞修补、网页开发与科学计算**

除了基准测试，官方还提供了三个任务演示，展示模型如何结合代码、工具与反馈，完成从分析到验证的工作流程。

### 漏洞分诊与修补

在网络安全漏洞分诊演示中，智能体读取新收到的漏洞报告，调查源代码和产品上下文，并在隔离沙箱中复现缺陷。随后编写补丁、持续验证和迭代，直到用于验证的漏洞利用不再奏效：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f2717117&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZQ73A7z9UVbtnSs9tic589ohHpcy7y8QfdXgVmj7ibTBLD3icbyqV9VSU5Drh1jaLJ8DmpF6ibCSy8CYTibqpbkhcHhicOBhmQGgzdwU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

### 构建交互式 3D 网页

在网页开发演示中，Mistral Large 4 在没有人类帮助的情况下构建了Orbital Trace，一个实时展示约 19,000 颗绕地球运行的卫星和碎片的 3D 地图。  
模型获取真实追踪数据、编写应用，并在浏览器中使用应用，检查自身的错误与性能问题。随后根据独立评审者的反馈继续修复，直到所有要求通过：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7ea1cf20&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fia2awwZLWFZTygrogE058JwrtbGpylO68CJGG50dHbZzxB1u6s7iaEknZmZUtia16YILXFf9fMfmdc8Myr28608tk3PG9K4llLTsCpDessYkdQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

### 开发量子化学求解器

在科学计算演示中，模型从零编写软件，计算电子在分子中的分布，并使用标准化学工具核验结果。  
随后，模型围绕求解器构建了交互式 3D 页面：用户可以选择苯或水等分子，通过滑块拉开分子，观察化学键断裂过程中电子的重新分布：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=06d8e6c2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZTObiawOlows4BRuOtddxFiaPM1wcYahlgaQYDdKa6EbWpVtMXF9J1rhbaQYzt5088j9NSyxib9icWJz2SicQcQb7cUTB5BeJErUj1Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**03**

**本地部署与推理**

Mistral Large 4 支持 Transformers、SGLang 和 vLLM 推理，官方推荐使用 vLLM 部署服务。以下以 Linux、单机 8×B300 为例，使用 FP8 权重；NVFP4 版本面向Blackwell GPU，可降低显存占用。

### 模型下载

从魔搭社区下载 FP8 模型：

pip install modelscope

modelscope download --model mistralai/Mistral-Large-4-1T-A52B \

  --local\_dir mistralai/Mistral-Large-4-1T-A52B

如需使用 NVFP4，可改为下载以下版本，无需同时下载两个模型：

modelscope download --model mistralai/Mistral-Large-4-1T-A52B-

NVFP4 \

  --local\_dir mistralai/Mistral-Large-4-1T-A52B-NVFP4

两个版本均内置 DSpark 草稿头，无需额外下载草稿模型。

### Transformers 推理

从 Transformers 主分支安装：

pip install torch accelerate pillow

pip install git+<https://github.com/huggingface/transformers>

在执行模型下载命令的目录中，将以下代码保存为 inference.py 。示例使用 FP8 模型，并通过张量并行和专家并行加载：

import os

from PIL import Image

from transformers import AutoProcessor, AutoModelForMultimodalLM,

DistributedConfig

model\_path = "mistralai/Mistral-Large-4-1T-A52B"

world\_size = int(os.environ["WORLD\_SIZE"])

config = DistributedConfig(tp\_size=world\_size, ep\_size=world\_size)

processor = AutoProcessor.from\_pretrained(model\_path)

model = AutoModelForMultimodalLM.from\_pretrained(

    model\_path, distributed\_config=config, dtype="auto",

)

messages = [{"role": "user", "content": [

    {"type": "image", "image": Image.open("image.jpg")},

    {"type": "text", "text": "描述这张图片。"},

]}]

inputs = processor.apply\_chat\_template(

    messages, add\_generation\_prompt=True, tokenize=True,

    return\_dict=True, return\_tensors="pt",

    reasoning\_effort="medium",

).to(model.device).to(model.dtype)

input\_len = inputs["input\_ids"].shape[-1]

outputs = model.generate(\*\*inputs, max\_new\_tokens=256)

if int(os.environ["RANK"]) == 0:

    print(processor.decode(

        outputs[0][input\_len:], skip\_special\_tokens=False,

    ))

将 image.jpg 替换为本地图片，使用 8 张 GPU 运行：

torchrun --nproc-per-node 8 inference.py

纯文本推理时，将 messages 替换为：

messages = [{"role": "user", "content": "解释张量并行与专家并行的区

别。"}]

### SGLang 部署

拉取包含 Mistral Large 4 支持的官方镜像：

docker pull lmsysorg/sglang:mistral-large-4

在执行模型下载命令的目录中启动服务，挂载本地权重并开启 DSpark：

docker run --gpus all --ipc=host \

  -p 30000:30000 \

  -v "$PWD/mistralai:/models:ro" \

  --entrypoint sglang \

  lmsysorg/sglang:mistral-large-4 serve \

  --model-path /models/Mistral-Large-4-1T-A52B \

  --tp-size 8 \

  --mem-fraction-static 0.85 \

  --speculative-algorithm DSPARK \

  --max-running-requests 64 \

  --reasoning-parser auto \

  --tool-call-parser auto \

  --host 0.0.0.0 \

  --port 30000

使用 NVFP4 时，将 --model-path 改为 /models/Mistral-Large-4-1T-A52B-NVFP4 。移除 --speculative-algorithm DSPARK 即可关闭推测解码。

### vLLM 部署

拉取官方专用镜像：

docker pull vllm/vllm-openai:mistral-large-4

在执行模型下载命令的目录中启动服务，开启推理解析、工具调用和 DSpark：

docker run --runtime nvidia --gpus all --ipc=host \

  -p 8000:8000 \

  -v "$PWD/mistralai:/models:ro" \

  vllm/vllm-openai:mistral-large-4 \

  --model /models/Mistral-Large-4-1T-A52B \

  --tensor-parallel-size 8 \

  --tool-call-parser mistral \

  --reasoning-parser mistral \

  --enable-auto-tool-choice \

  --gpu-memory-utilization 0.85 \

  --speculative-config'{"method":"dspark","num\_speculative\_tokens":3}'

使用 NVFP4 时，将模型路径替换为对应目录，并加入该版本必需的 KV 缓存参数：

--model /models/Mistral-Large-4-1T-A52B-NVFP4 \

--kv-cache-dtype fp8\_ds\_mla

显存不足时，可降低 --max-model-len 和 --max-num-seqs ，分别限制上下文⻓度和并发请求数。

### 调用本地服务

安装 OpenAI SDK：

pip install openai

通过 OpenAI 兼容接口调用 vLLM 服务。使用 SGLang 时，将端口改为 30000 ：

from openai import OpenAI

client = OpenAI(base\_url="<http://127.0.0.1:8000/v1>",

api\_key="EMPTY")

model = client.models.list().data[0].id

response = client.chat.completions.create(

    model=model,

    messages=[{

        "role": "user",

        "content": "解释张量并行与专家并行的区别。",

    }],

    reasoning\_effort="medium", # 可选 low、medium、high

    temperature=1.0,

    top\_p=0.95,

    max\_completion\_tokens=4096,

)

message = response.choices[0].message

print("推理过程：", message.reasoning)

print("回答：", message.content)

max\_completion\_tokens 同时包含推理过程和最终回答的 Token。快速问答可选择 low ，日常任务使用 medium ，复杂推理和智能体任务使用 high 。

点击阅读原文，即可跳转模型链接~

---

```
```
👇点击关注ModelScope公众号获取

更多技术信息~
```
```

[阅读原文](https://modelscope.cn/collections/mistralai/Mistral-Large-4)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=196b64aa&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk3NTc1NTU0Mw%3D%3D%26mid%3D2247515185%26idx%3D1%26sn%3D4250de4785687f0d0a817eb9ee0de5e8)
