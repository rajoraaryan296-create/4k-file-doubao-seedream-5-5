---
layout: default
title: "豆包 Seedream 5.5 的 4K 档已同步到 TryAllAPI：打开模型广场就能核对定价并开始调用"
description: "官方已经为豆包 Seedream 5.5 上线 4K。对要在聚合站里直接调用的人来说，更要紧的通常是：平台有没有同步、新档位怎么计费、自己怎么开始用。"
---

# 豆包 Seedream 5.5 的 4K 档已同步到 TryAllAPI：打开模型广场就能核对定价并开始调用

官方已经为豆包 Seedream 5.5 上线 4K。对要在聚合站里直接调用的人来说，更要紧的通常是：平台有没有同步、新档位怎么计费、自己怎么开始用。

2026 年 11 月 30 日（Asia/Shanghai），打开 [TryAllAPI](https://tryallapi.com/pricing)（也称为 MomoAPI）的「模型广场」，搜索 `doubao-seedream-5-5`，已经能看到模型 `doubao-seedream-5-5-261028` 列出了新增的 4K 档。同步口径是：已同步官方上线 4K 以及更新定价，新增 4K 档，其余档位价格不变。下面按当天模型广场的页面原文整理，价格以美元计；之后如有调整，以你调用当天的页面为准。

![TryAllAPI 模型广场搜索 doubao-seedream-5-5，结果卡片为 doubao-seedream-5-5-261028，标价 0.0374 美元起](https://upload.maynor1024.live/file/1796028733318_10-tryallapi-plaza.png)

## 先在模型广场确认型号和入口

模型广场地址是 [https://tryallapi.com/pricing](https://tryallapi.com/pricing)。当天页面上，这张模型卡片写明的信息是：

- 模型 ID：`doubao-seedream-5-5-261028`
- 供应商：Doubao
- 类型：图像；标签：绘画
- 计费方式：按张计费
- 卡片标价：模型价格 $0.0374 起
- 可用令牌分组：`doubao-image-2`

点开卡片后，详情里的接口是：`POST image-generation`，路径为 `/v1/images/generations`。

![TryAllAPI 模型广场中 doubao-seedream-5-5-261028 的卡片：类型为图像，标签为绘画，按张计费，价格从 0.0374 美元起](https://upload.maynor1024.live/file/1796028729601_10-tryallapi-plaza-card.png)

## 模型能力以页面说明为准

模型详情「基本信息」里的原文是：

> Doubao Seedream 5.5（以下简称 Seedream 5.5）支持文生图、单图生图和多参考图生图，并进一步增强多轮编辑一致性、原生 RGBA 图片生成和图层拆分能力。图层拆分时，模型最多可输出 1 张底图和 99 个图层，并可为规整文字图层返回文字内容、位置和近似视觉样式等富文本 OCR 信息。

也就是说，除了文生图和参考图生图，页面还写到了多轮编辑一致性、原生 RGBA 和图层拆分。调用前先看完详情说明，不要自行补充页面没有写到的能力。

![TryAllAPI 模型详情页：左侧为 Seedream 5.5 基本信息，右侧为 POST /v1/images/generations 接口，下方已展开分组价格](https://upload.maynor1024.live/file/1796028733688_11-tryallapi-model-detail.png)

## 4K 是计费档位名，调用时不要传 size: "4K"

这一点需要特别看清。

在 `doubao-image-2` 的分组价格里，4K 是按输出像素划分出来的计费档，不是接口里可以直接填写的尺寸预设。页面写得很明确：`size` 不支持写 `4K`，请传像素尺寸，例如 `3840x2160`。如果 `size` 留空，将按 2K 计费。

计费说明原文是：

> 按张计费：单张输出 ≤2,601,123 像素为低档，2,601,124~4,624,220 像素为高档（空 size 按 2K），4,624,221~8,294,400 像素为 4K 档（size 不支持写 4K，请传像素尺寸，如 3840x2160）；每张输入图另计；图层拆分时底图和每个图层逐张计费

按当天模型广场展示的美元价格，各档如下：

| 计费项 | 说明 | 价格 |
| --- | --- | ---: |
| 1K / 1.5K | 输出 ≤2,601,123 像素 | $0.0374 / 张 |
| 2K | 输出 2,601,124~4,624,220 像素（默认 2K） | $0.0655 / 张 |
| 4K | 输出 4,624,221~8,294,400 像素（如 3840x2160，需传像素尺寸） | $0.1477 / 张 |
| 输入图片 | 每张（参考图或待拆分的原图） | $0.0150 / 张 |

请注意：这些是 TryAllAPI 模型广场上的美元标价，不是官方人民币价。使用参考图，或对原图做图层拆分时，输入图会另计；图层拆分时，底图和每个图层都会按张计费。

![TryAllAPI 模型详情中 doubao-image-2 分组的按张计费表：1K/1.5K 为 0.0374 美元，2K 为 0.0655 美元，新增 4K 档为 0.1477 美元，输入图片为 0.0150 美元](https://upload.maynor1024.live/file/1796028735722_12-tryallapi-pricing-tiers.png)

## 官方侧只作为同步背景，不要和广场美元价混看

作为背景，同一天查阅的火山引擎方舟文档里，`doubao-seedream-5-5` 的官方定价是人民币：输入 0.05 元/张；输出按像素分成三档，分别是 P≤2.61M 为 0.13 元/张、2.61M<P≤4.63M 为 0.23 元/张，以及新增的 4.63M<P≤8.30M 为 0.52 元/张。官方教程还写到，自定义尺寸范围可到 2880x2880，16:9 最高为 3840×2160（4K UHD-1）；教程里点名的预设档位仍是 1K / 1.5K / 2K。这也和 TryAllAPI 页面上「不要把 size 写成 4K，请传像素尺寸」的提醒一致。

这组官方数字只用来说明：对应高像素的新档已经出现在官方定价里，TryAllAPI 模型广场已经同步了 4K 档。实际查看报价和发起调用，请以 TryAllAPI 上的美元价格为准，不要把两边的数字直接换算或混用。

![火山引擎方舟模型定价页中 doubao-seedream-5-5 的官方人民币报价：输入 0.05 元/张，输出新增 4.63M 至 8.30M 像素档，价格为 0.52 元/张](https://upload.maynor1024.live/file/1796028903276_03-pricing-docs-seedream-55-row.png)

## 现在就可以注册，并到模型广场开始调用

如果已经决定用 Seedream 5.5 出更高像素的图，可以按这几步开始：

1. 先到 [TryAllAPI 注册页](https://tryallapi.com/register?aff=5A6A) 开通账号。
2. 打开 [模型广场](https://tryallapi.com/pricing)，搜索 `doubao-seedream-5-5`，点开 `doubao-seedream-5-5-261028`，核对分组价格和接口信息。
3. 调用 `POST /v1/images/generations`。若要走 4K 档，不要传 `size: "4K"`，而是传入像素尺寸，例如 `3840x2160`。

注册入口：[https://tryallapi.com/register?aff=5A6A](https://tryallapi.com/register?aff=5A6A)

模型广场：[https://tryallapi.com/pricing](https://tryallapi.com/pricing)

动手前再核对一遍：TryAllAPI 上的价格是美元、按张计费；4K 是计费档位名；空 `size` 按 2K 计；输入图会另计，图层拆分时底图和每个图层逐张计费。具体数字以你调用当天的模型广场为准。
