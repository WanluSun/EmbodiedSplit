# EmbodiedSplit

**[Where Should Models Run? A Collaborative Inference Framework for Embodied Intelligence in 6G](https://arxiv.org/abs/2611.11023)**

Wanlu Sun · Zhenhui Yuan · Xiang Ji · Yi Han · Qing Li · Gan Zheng

这项工作由华威大学 CCR Lab、武汉理工大学 Dr. Yi Han 团队和南昌大学 Dr. Xiang Ji 共同完成。

[论文 PDF](paper/where-should-models-run.pdf) · [演示视频](media/jetson-5g-demo.mp4?raw=true) · [系统安装](docs/jetson-setup.zh-CN.md) · [私有 5G](docs/private-5g.md) · [BibTeX](paper/citation.bib) · [English](README.md)

**机器人应该在本地运行多少层，再把中间特征发给边缘服务器？** 端到端时延最低的切分点取决于模型结构和无线信道条件。论文提出由边缘服务器选择切分点，综合考虑机器人端计算、特征传输和边缘端计算各自所需的时间。

## 关键结论

**在不同信道条件下，最优切分点因模型而异。** [仿真结果（实验 A，表 II）](https://arxiv.org/pdf/2611.11023v1#page=8)显示，在较差的信道条件下，ResNet-101 在第 31 个残差块后切分最快，Qwen2.5-VL-7B 则在 SM 处切分最快。OpenVLA-7B 在五种条件下均以 S1 为最优切分点。

| 模型 | 优 | 良 | 一般 | 差 | 很差 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| ResNet-101 | 第 4 块 | 第 4 块 | 第 8 块 | 第 31 块 | 第 31 块 |
| Qwen2.5-VL-7B | S1 | S1 | S1 | SM | SM |
| OpenVLA-7B | S1 | S1 | S1 | S1 | S1 |

表中列出各模型在所测候选点中端到端时延最低的切分位置。ResNet-101 的数字是 Jetson Nano 执行的残差块数，两个多模态模型的 S1 分别表示各自测试中最早的视觉切分点。

**关键在于多做的计算能减少多少传输量。** ResNet-101 在较深的切分点产生更小的特征图。Qwen2.5-VL-7B 的视觉编码块保持特征维度不变，直到在本地执行图像块合并（SM）才会减少传输量。在 OpenVLA-7B 上，后移切分点节省的传输时间不足以抵消新增的本地计算时间。[各模型切分点的定义见论文第 7 页。](https://arxiv.org/pdf/2611.11023v1#page=7)

## 实验设置与演示

实机实验采用私有 5G 独立组网。搭载摄像头的移动机器人需要识别穿黑色上衣、背白色背包的人。

在私有 5G 实机实验中，我们比较了 **Qwen2.5-VL-7B** 在机器人端 Jetson AGX Xavier 和边缘端 Jetson AGX Thor 之间的五种切分方案。五种方案都由 Thor 运行语言解码器。

- **S1** — Xavier 执行视觉编码器的前 8 个 Transformer 块，随后将中间特征发给 Thor。
- **SM** — Xavier 执行全部 32 个视觉 Transformer 块，并在本地合并图像块。这样会增加机器人端的计算量，但能减少发给 Thor 的数据量。

**C1、C2 和 C3** 表示机器人驶离基站再返回的过程中实测的三种无线链路条件。三者按 **S1 下的通信时延** 从低到高排列。通信时延由 HTTP 往返时间减去 Thor 的服务端处理时间得到。

[21 秒演示视频](media/jetson-5g-demo.mp4?raw=true)先介绍硬件与模型部署。**00:07** 可以看到机器人和目标人物，**00:11** 进入 Thor 的推理输出界面，**00:15** 展示网络监控面板。面板显示网络往返时延，论文另行测量了端到端推理时延。

<p align="center">
  <a href="media/jetson-5g-demo.mp4?raw=true"><img src="media/preview.webp" width="736" alt="移动机器人通过私有 5G 与 Jetson Thor 协作识别目标人物。视频依次展示硬件、检测框、推理日志和网络监控面板。"></a>
  <br>
  <em>机器人端 Jetson AGX Xavier · 私有 5G 网络 · 边缘端 Jetson AGX Thor</em>
</p>

## 运行 Qwen2.5-VL-7B 时，什么时候值得让机器人多算几层？

下表的时延单位均为毫秒/帧。粗体标出每种条件下五个候选切分点中的最低端到端时延。

| 链路条件 | S1 通信时延 | S1 端到端时延 | SM 端到端时延 | 最快切分点 |
| :--- | ---: | ---: | ---: | :---: |
| C1 | 344.96 | **2,426.73** | 2,461.97 | S1 |
| C2 | 714.65 | 3,062.52 | **2,859.98** | SM |
| C3 | 2,362.33 | 5,957.38 | **4,834.09** | SM |

在 C1 下，SM 在传输和边缘处理上节省的时间不足以抵消 Xavier 增加的计算时间，S1 每帧快 **35.24 毫秒**。在 C2 和 C3 下，从 S1 切换到 SM 后，端到端时延分别降低了 **6.61%** 和 **18.86%**。

**时延最低和边缘端能耗最低的切分点可能不同。** 在 C1 下，S1 最快，而在图像块合并前切分（S4）时，Thor 每帧能耗最低。在 C3 下，从 S1 改为 SM 还使 Thor 每帧能耗从 46.45 J 降至 39.55 J，降幅为 **14.85%**。

实验设置详见[论文原文 Test B（第 7–9 页）](https://arxiv.org/pdf/2611.11023v1#page=7)，五个切分点的完整实测数据见[表 III（第 8 页）](https://arxiv.org/pdf/2611.11023v1#page=8)。

## 搭建实验平台

| 步骤 | 在线阅读 | 下载 |
| --- | --- | --- |
| 1. 安装 Jetson 操作系统，逐台核对版本 | [中文](docs/jetson-setup.zh-CN.md) · [English](docs/jetson-setup.md) | [双语 Word](docs/jetson-setup-bilingual.docx?raw=true) |
| 2. 检查私有 5G 数据通路、验证连通性并发送测试数据包 | [私有 5G 指南（英文）](docs/private-5g.md) | [ZIP 压缩包](docs/private-5g.zip?raw=true) |

安装指南覆盖四台 Xavier 和一台 Thor，视频展示其中一台移动机器人。ZIP 中是 Markdown 格式的网络指南。

## 论文引用

如使用这些材料，请引用 [arXiv 论文](https://arxiv.org/abs/2611.11023)。仓库中的 [PDF](paper/where-should-models-run.pdf) 为 2026 年 11 月 7 日提交的 v1。

```bibtex
@article{sun2026should,
  title={Where Should Models Run? A Collaborative Inference Framework for Embodied Intelligence in 6G},
  author={Sun, Wanlu and Yuan, Zhenhui and Ji, Xiang and Han, Yi and Li, Qing and Zheng, Gan},
  journal={arXiv preprint arXiv:2611.11023},
  year={2026}
}
```
