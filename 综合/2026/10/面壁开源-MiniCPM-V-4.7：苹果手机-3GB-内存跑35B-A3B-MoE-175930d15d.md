---
title: "面壁开源 MiniCPM-V 4.7：苹果手机 3GB 内存跑35B-A3B MoE"
source: "魔搭ModelScope社区"
category: "综合"
score: 88
published: "2026-10-13T20:56:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247514501&idx=1&sn=4943e4d29dc29d8a890477a0ce77fb1c"
tags: ["MiniCPM-V 4.7", "端侧MoE", "35B-A3B"]
---

# 面壁开源 MiniCPM-V 4.7：苹果手机 3GB 内存跑35B-A3B MoE

OpenBMB开源MiniCPM-V 4.7，含35B-A3B与1B两规格，为首个端侧MoE多模态模型，在iPhone 17 Pro Max上以3GB内存实现13+ token/s解码。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247514501&idx=1&sn=4943e4d29dc29d8a890477a0ce77fb1c)

## 内容

魔搭ModelScope社区 2026-10-13 20:56 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=665324dc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZSgfRiaQ1CsGZBubNMLV5HQt5J6oOV03DDqwrfBk2eJY839CupuJMbQyGDR5Q5xxGKCNMialp0bn7D8P5g8kKt6xMweSHI9LA61k%2F0%3Fwx_fmt%3Djpeg)

面壁智能开源 MiniCPM-V 4.7：推出业界首个端侧 MoE 多模态模型，在 iPhone 上仅需 3GB 内存即可流畅运行 35B 参数大模型，刷新端侧推理效率新标杆。

OpenBMB 发布并开源 MiniCPM-V 4.7，提供 35B-A3B 和 1B 两种规格，聚焦端侧多模态能力与推理效率。其中，35B-A3B 是 MiniCPM-V 系列首个 MoE 模型，可在 iPhone 17 Pro Max 上以仅 3 GB 内存实现 13+ token/s 的解码速度。

MiniCPM-V 4.7 的 35B-A3B 与 1B 同时刷新了性能—效率帕累托前沿。Instruct 模式下，35B-A3B 以更短的推理时间超过 Qwen3.6 35B-A3B，1B 在综合得分和推理效率上均显著领先 Qwen3.5 0.8B。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cd505740&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZTSkEmqrKToALCzrhiayibKaoAHNWPTzmXtic0BmX7yib9ICQlbSCCsavWjT8EvxXBgBkR59XYVgJ3iaPibW7xRjwqFe1gewxVvOuPRs%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

开源地址：

* 模型链接（35BA3B）

  <https://modelscope.cn/models/OpenBMB/MiniCPM-V-4.7-35B-A3B>
* 模型链接（1B）

  <https://modelscope.cn/models/OpenBMB/MiniCPM-V-4.7-1B>
* 代码仓库：

  <https://github.com/OpenBMB/MiniCPM-V>

```
# 01 完整性能评估
```

**35B-A3B：视觉语言与纯语言能力**

**OpenBMB 给出了 35B-A3B 在 Instruct 模式下的视觉语言与纯语言评测结果。视觉语言部分覆盖综合多模态理解能力，语言部分用于观察 MoE 模型在通用语言任务上的表现。**

视觉语言能力：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1c737b93&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZQCiaVQxtb9zZLCcwJduJ5AgIibUbskZt7Dc682FY3MQGicLT5erLTIVUoPO43IjnOfaIRI0sTfBeGITHZoooD3uib47vTqEZuM9tc%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

纯语言能力：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fc36d47f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fia2awwZLWFZQEN0hicKrTPCRibsEZ0V6nJ7gg5icLzPsvibv8cwl6eO7O75wKe10xFrUmWPOaIZxVddTRA24Voib38a4WIm2Slvdj84iaVvebFDe5g%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

### 1B：小参数端侧模型的完整评测

1B 版本面向更严格的端侧资源约束。相较 MiniCPM-V 4.6 继续提升基础能力，并在性能与推理耗时之间取得更高的能力密度。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c3e96b8d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZSuHPs9AXNFnxjjwoMEO4gXKKEELfRFCialAb4AQWqVo4nnF6MBYd5POHR0NtuJjPicD1Z6dlGydJF6C4rYD7uO6dXQQy5MUPiavs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

```
# 02 端侧能力与效率
```

### 无损且流畅的 MoE 端侧推理

MoE 的总参数量可以远大于单个 token 的激活参数量，但端侧设备仍需处理全部专家权重的存储与调度。不同 token 在不同层可能选择不同专家，设备内存通常无法同时容纳所有权重；若把权重保存在 SSD 中并按需加载，频繁读写又会带来明显等待，难以满足实时交互。

固定整段 prompt 的专家子集虽然可以降低加载频率，却会限制后续 token 的动态路由，可能排除模型原本会选择的专家。MiniCPM-V 4.7 35BA3B 的目标是同时解决这两个问题：不改变模型原有路由结果，同时减少有限内存与带宽下的加载等待。

具体方案由三项技术协同组成：

* LES（前瞻专家调度）　利用跨层路由预测，提前加载下一层可能用到的专家。预测只负责预取和调度，实际计算仍遵循模型原有的 token 级路由；未命中的专家也会正常加载并参与计算。
* 精细的层级量化　降低专家权重的存储占用和访存开销，使专家加载更适合端侧内存与带宽条件，同时保持模型能力。
* DSpark 投机采样适配　将投机采样与端侧推理流程结合，与专家调度和量化协同提升解码效率。

这套方案使 35B-A3B 在 iPhone 17 Pro Max 上仅占用 3 GB 内存，即可达到 13+ token/s 的解码速度。

典型示例：

MiniCPM-V 4.7 可部署到手机和平板。以下三段素材均为原文提供的设备端未经剪辑屏幕录制，分别展示 35B-A3B 与 1B 在不同设备上的运行效果。

|  |  |  |
| --- | --- | --- |
| 35B-A3B 在 iPhone 17 Pro Max 上运行： | 35B-A3B 在 iPad M4 上运行 | 1B 在 iPhone 17 Pro Max 上运行 |
|  |  |  |

```
# 03 本地推理
```

### 模型下载

以下命令将 35B-A3B 下载到本地目录；如需 1B 版本，将模型 ID 替换为 `OpenBMB/MiniCPM-V-4.7-1B`。

```
modelscope download --model OpenBMB/MiniCPM-V-4.7-35B-A3B \  
  --local_dir ./MiniCPM-V-4.7-35B-A3B
```

### 通过 Tranformers 推理

环境安装：

```
pip install "transformers[torch]>=5.18.0" torchvision torchcodec
```

推理脚本：

```
import torch  
from transformers import AutoModelForImageTextToText, AutoProcessor  
  
  
model_id = "openbmb/MiniCPM-V-4.7-35B-A3B"  
  
  
processor = AutoProcessor.from_pretrained(model_id)  
model = AutoModelForImageTextToText.from_pretrained(  
    model_id, torch_dtype="auto", device_map="auto"  
)  
# 推荐使用 Flash Attention 2 以获得更好的加速与显存节省，  
# 尤其在多图和视频场景下效果显著。  
# model = AutoModelForImageTextToText.from_pretrained(  
#     model_id,  
#     torch_dtype=torch.bfloat16,  
#     attn_implementation="flash_attention_2",  
#     device_map="auto",  
# )
```

图片推理：

```
messages = [  
    {  
        "role": "user",  
        "content": [  
            {"type": "image", "url": "https://huggingface.co/datasets/openbmb/DemoCase/resolve/main/refract.png"},  
            {"type": "text", "text": "What causes this phenomenon?"},  
        ],  
    }  
]  
downsample_mode = "16x"  # Using `downsample_mode="4x"` for Finer Detail  
inputs = processor.apply_chat_template(  
    messages, tokenize=True, add_generation_prompt=True,  
    return_dict=True, return_tensors="pt",  
    downsample_mode=downsample_mode,  
    max_slice_nums=36,  
    enable_thinking=False,  
).to(model.device)  
generated_ids = model.generate(**inputs, downsample_mode=downsample_mode, max_new_tokens=512)  
generated_ids_trimmed = [  
    out_ids[len(in_ids):] for in_ids, out_ids in zip(inputs.input_ids, generated_ids)  
]  
output_text = processor.batch_decode(  
    generated_ids_trimmed, skip_special_tokens=True, clean_up_tokenization_spaces=False  
)  
print(output_text[0])
```

视频推理：

```
messages = [  
    {  
        "role": "user",  
        "content": [  
            {"type": "video", "url": "https://huggingface.co/datasets/openbmb/DemoCase/resolve/main/football.mp4"},  
            {"type": "text", "text": "Describe this video in detail. Follow the timeline and focus on on-screen text, interface changes, main actions, and scene changes."},  
        ],  
    }  
]  
downsample_mode = "16x"  # Using `downsample_mode="4x"` for Finer Detail  
inputs = processor.apply_chat_template(  
    messages, tokenize=True, add_generation_prompt=True,  
    return_dict=True, return_tensors="pt",  
    downsample_mode=downsample_mode,  
    max_num_frames=128,  
    stack_frames=1,  
    max_slice_nums=1,  
    use_image_id=False,  
    enable_thinking=False,  
).to(model.device)  
generated_ids = model.generate(**inputs, downsample_mode=downsample_mode, max_new_tokens=2048)  
generated_ids_trimmed = [  
    out_ids[len(in_ids):] for in_ids, out_ids in zip(inputs.input_ids, generated_ids)  
]  
output_text = processor.batch_decode(  
    generated_ids_trimmed, skip_special_tokens=True, clean_up_tokenization_spaces=False  
)  
print(output_text[0])
```

```
# 04 模型微调
```

ms-swift 支持使用对 MiniCPM-V-4.7-1B / 35B-A3B 进行训练。ms-swift 是魔搭社区官方提供的大模型训练框架，开源地址：<https://github.com/modelscope/ms-swift>

环境准备：

```
pip install git+https://github.com/modelscope/ms-swift.git  
pip install "transformers>=5.18.0" -U  
# 更多依赖安装参考: https://swift.readthedocs.io/zh-cn/latest/Instruction/安装.html
```

多模态 SFT 脚本如下

```
# 16GiB  
CUDA_VISIBLE_DEVICES=0 \  
swift sft \  
--model OpenBMB/MiniCPM-V-4.7-1B \  
--dataset 'AI-ModelScope/LaTeX_OCR:human_handwrite  
#2000  
' \  
--load_from_cache_file true \  
--tuner_type full \  
--torch_dtype bfloat16 \  
--attn_impl sdpa \  
--max_length 2048 \  
--num_train_epochs 2 \  
--per_device_train_batch_size 8 \  
--gradient_accumulation_steps 1 \  
--learning_rate 1e-5 \  
--lr_scheduler_type cosine \  
--split_dataset_ratio 0 \  
--logging_steps 1 \  
--save_steps 100 \  
--dataset_num_proc 4 \  
--dataloader_num_workers 4 \  
--output_dir output
```

训练后对验证集进行推理：

```
CUDA_VISIBLE_DEVICES=0 swift infer \  
--model output/vx-xxx/checkpoint-xxx \  
--val_dataset latex_test3.jsonl \  
--max_new_tokens 256 \  
--temperature 0 \  
--attn_impl sdpa \  
--stream false
```

推送微调后的模型到ModelScope：

```
swift export \      
  --adapters output/vx-xxx/checkpoint-xxx \  
  --push_to_hub true \  
  --hub_model_id '<your-model-id>' \  
  --hub_token '<your-sdk-token>'
```

```
点击阅读原文，即可跳转模型链接~
```

```

```

---

```
```
👇点击关注ModelScope公众号获取

更多技术信息~
```
```

[阅读原文](https://modelscope.cn/models/OpenBMB/MiniCPM-V-4.7-35B-A3B)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=14aa3a7e&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk3NTc1NTU0Mw%3D%3D%26mid%3D2247514501%26idx%3D1%26sn%3D4943e4d29dc29d8a890477a0ce77fb1c)
