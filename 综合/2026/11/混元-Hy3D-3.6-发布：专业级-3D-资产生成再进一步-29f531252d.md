---
title: "混元 Hy3D 3.6 发布：专业级 3D 资产生成再进一步"
source: "腾讯混元"
category: "综合"
score: 88
published: "2026-11-27T11:02:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkwODU2OTQyNQ==&mid=2247499159&idx=1&sn=95de07805aca28681c983f8a73bdb8e9"
tags: ["Hy3D 3.6", "3D大模型", "PBR材质"]
---

# 混元 Hy3D 3.6 发布：专业级 3D 资产生成再进一步

腾讯混元官方发布 3D 大模型 Hy3D 3.6，优化高模与 PBR 材质贴图生成，已在腾讯云 Token Hub 提供 API。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkwODU2OTQyNQ==&mid=2247499159&idx=1&sn=95de07805aca28681c983f8a73bdb8e9)

## 内容

腾讯混元 2026-11-27 11:02 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b20cccb8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F7avdgR0YVzJPjloRib8iabfWcH0UrbZyjK6wzV9OCjrcnYUKs6aJ2hB8Tf9jbEmzYkWBbz2bBcFqj0EyHxdoMqQMESic0viaATRDejdGGfj1hias%2F0%3Fwx_fmt%3Djpeg)

API 服务已上线

今天，我们发布最新一代 3D 大模型 Hy3D 3.6。新版本面向专业 3D 创作，重点优化了高模和 PBR 材质贴图的生成能力。生成的几何表面整洁、结构清晰、高模刻画细腻，贴图质量也更高，可以为艺术家、建模师、技术美术和 3D 内容创作者提供高质量的 3D 资产。 

目前，Hy3D 3.6 已经上线腾讯云 Token Hub，对外提供 API 服务。腾讯 AI 创意智能体 Miora、腾讯游戏旗下专业资产生成平台 LAP、专业影视 AI 平台 WorkRally 等也已接入，用户可在这些产品中直接使用。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=35432a30&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F7avdgR0YVzKq1LRe56wMt2icyJ5z2pQcZVwY6IRWY7wtmFymshd8VgEbXvl5FEpZPp89l1icC5cDyg3jCDsp0L9xnLoubTJCc8XGXWW3Uq5JY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

腾讯内部组织的数百位专业 3D 美术与建模师盲测结果显示，Hy3D 3.6 的几何整体质量、纹理整体质量和可用性显著优于业界同类模型。几何方面，Hy3D 3.6 的大形结构还原度和清晰度更高，形体表达更合理，表面更平整，在表面质量、硬表面和结构表达上优势突出。纹理方面，色彩和细节更贴近原画，贴图更整洁，和模型形体的匹配度也更高。

与通用语言模型通过编写代码、组合基础图元来生成 3D 模型不同，Hy3D 3.6 作为原生 3D 生成模型，在训练阶段直接“学习” 3D 资产中几何、纹理与材质的分布，让模型生成可以进入专业生产工作流的原生资产。语言模型适合生成具有规则硬表面的 3D 资产、参数化零件和场景布局，尺寸可以精确修改，Hy3D 3.6 则更擅长角色、生物、服装和复杂道具的生成任务，能够还原原画的剪影与细腻曲面，并生成 PBR 贴图，为后续加工提供 3D 资产。

这类能力更贴近专业制作的实际要求：游戏高模需要清晰的部件结构和细腻但平整的表面，才能进入重拓扑和烘焙环节；手办和 3D 打印需要准确的大形和比例；影视数字资产的细节和材质则要经得起近看。Hy3D 3.6 针对这些场景的核心需求做了专项优化，在几何和材质贴图质量上显著提升。

**几何表面整洁：平面更平顺，曲面更自然**

表面杂乱、局部起伏和泥塑感，是生成高模中常见的问题。Hy3D 3.6 在表面质量上进行了专项优化，让生成的道具平面、服装曲面和硬表面部件呈现更整洁的几何形态，便于创作者观察造型并开展后续精修。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c71007e5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F7avdgR0YVzL791E0IBIjhX5xSSVxR2b8icgcgwzlqDm6ia5icX0SRZMHvFK0hKqOLrsR3Sh6Q9l0mbMFFXpTLWkFf8u1XxjxSrMuvI41W2aiajU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4330c065&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F7avdgR0YVzLLbF5tyhuKUtKgLzicBhSDZI73B5Sh5HQnenOplAXoP5HOVPKaNOBD4icNx2xEKO8qW1BxcsuicknNR81libGJpTOukFPFichd3LiaM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6c34d168&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F7avdgR0YVzL3p0bUmH76BQHHZRLv0XVlwOcUo41VVUSw2Q3uA4pfuGQHyB3WSn6evSFIcQvug8mI3PILIahA5tC4vLcKficTiaEHPibH54Miavw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**模型结构清晰：部件关系与边缘层次更易辨识**

一个便于继续加工的高模，需要让人看清部件之间的关系。Hy3D 3.6 在部件边界、结构层次和细小结构的表达上有显著的优势，生成的装备组成、护甲分层和饰品轮廓都清晰可见，创作者也更容易判断哪些部分需要保留、调整或重建。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2539e905&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F7avdgR0YVzJP0vz5BDa0kYGZmSFEqY8u4QSaY8uiaZ5AyMsG2tMrn7Rib4P5P3A1SZW36JrJhuakzbqiboA87Fj0phRSa2vQ039qQX04wpBgMQ%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**高模刻画细腻：从整体造型到面部与服装层次**

面部形态和细节刻画一直是角色生成的难点。Hy3D 3.6 在面部形态、服装褶皱和局部细节上的产出更稳定、层次也更丰富，可以生成角色整体造型、面部细节和配套服装，作为角色雕刻和服装细节制作的基础。创作者可以从整体比例入手，再围绕面部、衣料起伏和配饰开展局部修改。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=48063f2b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F7avdgR0YVzLyrCuVLzicnFHxYGan2qndOe4ibdbZXjUNPgeGRocHgqjudBeCvNnrL3ncIrfR1IpFLmaaMwWJ4lF8uO1UFVGMsDTx0hFI4fiaVA%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**材质贴图合理：从几何造型延伸到表面质感**

三维资产的外观，既来自几何造型，也来自表面的色彩与材质。Hy3D 3.6 提供 PBR 材质贴图生成能力，将高模的形体表达与材质表现结合起来，为角色的皮肤、服装与护甲，以及道具的金属、木材与皮革等表面提供质感表现的基础。

创作者可以在观察角色轮廓、服装分层和道具部件的同时，查看不同部位的配色与材质效果，再围绕美术风格开展局部调整。生成的贴图也可用于后续材质制作、渲染展示和引擎内效果验证，让 3D 资产从形体延伸到外观，为三维制作提供更完整的创作起点。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9aaa4b86&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F7avdgR0YVzL2LD7bEFuF6pTZNMEKIGJV9ibnyFa5NkGFgFdLFNoQhbEfBMASz5E27Rm9yibgPvqzrL57NNuOJo7ibNXqLAtp1NKs7KmVg2jB9I%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**全新数据引擎、原生几何纹理表征、后训练强化，模型产出更符合需求**

围绕数据、模型架构和后训练，Hy3D 3.6 进行了全面优化，显著提升了模型的生成质量。

在数据层面，混元 3D 团队组织了一套“敏捷评测—数据引擎—算法实验”的数据迭代流程。评测定义数据的“理想态”，数据引擎补充高质量及弱项数据，算法实验再将数据效果反馈到评测与下一轮数据迭代，从而让优质的反馈和数据形成循环，提升模型表现。

在原生几何纹理表征上，Hy3D 3.6 通过 VAE 将几何和纹理压缩为统一的稀疏潜在表示，再通过 DiT 生成与参考图相符的几何和纹理，让生成的资产在细节生动的同时，也能保留和谐的纹理贴图。

在后训练阶段，通过多专家生产多样化偏好候选，结合优胜样本 SFT 与偏好数据 DPO 进行模型效果提升，让模型的产出能更加符合使用者偏好。

腾讯混元 3D 负责人表示：“ 3D 生成的竞争重点正在从「能看」转向「能用」，拓扑、分件、UV 和 PBR 材质等生产可用性越来越关键。未来，3D 内容生产也会与 Agent 进一步结合，在这一过程中，语言模型负责理解与调度，原生 3D 模型负责造型与材质。这也意味着，3D 模型需要更高质量、更稳定的批量生产能力。”

自 2024 年 11 月发布并开源首代模型以来，混元 3D 陆续向社区开放了多个版本，为全球开发者和研究者提供了可以直接使用、也可以二次开发的 3D 生成基础模型。截至目前，混元 3D 系列模型的社区下载量已超过 653 万，是全球下载量领先的 3D 开源模型之一。

经过多轮迭代，混元 3D 已形成两条技术路线：一条侧重高质量 3D 高模资产生成，另一条侧重更符合专业美术规范的 3D 低模资产生成。混元 3D 将继续提升模型的生成质量与稳定性，与开发者和创作者一起，推动 3D 生成技术在专业场景中落地。

生成示例展示：

使用入口：

* 腾讯混元 3D 创作引擎（用户可免费体验 5 次/天）：<https://3d.hunyuan.tencent.com/>
* 腾讯云 API 调用地址（新用户开通服务后可获得 100 积分免费体验额度）：<https://cloud.tencent.com/product/ai3d>

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=1dde2d78&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkwODU2OTQyNQ%3D%3D%26mid%3D2247499159%26idx%3D1%26sn%3D95de07805aca28681c983f8a73bdb8e9)
