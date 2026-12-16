# EmbodiedSplit

**[Where Should Models Run? A Collaborative Inference Framework for Embodied Intelligence in 6G](https://arxiv.org/abs/2611.11023)**

Wanlu Sun · Zhenhui Yuan · Xiang Ji · Yi Han · Qing Li · Gan Zheng

This work was carried out jointly by the CCR Lab at the University of Warwick, Dr. Yi Han’s team at Wuhan University of Technology, and Dr. Xiang Ji at Nanchang University.

[Paper PDF](paper/where-should-models-run.pdf) · [Demo MP4](media/jetson-5g-demo.mp4?raw=true) · [Jetson setup](docs/jetson-setup.md) · [Private 5G](docs/private-5g.md) · [BibTeX](paper/citation.bib) · [简体中文](README.zh-CN.md)

**How much of a vision model should a robot run before sending features to the edge?** The split that minimizes end-to-end latency depends on both the model architecture and the wireless channel. We propose a framework in which the edge server selects the split by weighing computation on each device against the time needed to transmit intermediate features.

## Key findings

**The optimal split varies by model across different channel conditions.** The [simulations (Test A, Table II)](https://arxiv.org/pdf/2611.11023v1#page=8) show that under poor channel conditions, ResNet-101 and Qwen2.5-VL-7B favored later splits. OpenVLA-7B favored the same early split across all five conditions.

| Model | Excellent | Good | Fair | Poor | Bad |
| :--- | :---: | :---: | :---: | :---: | :---: |
| ResNet-101 | Block 4 | Block 4 | Block 8 | Block 31 | Block 31 |
| Qwen2.5-VL-7B | S1 | S1 | S1 | SM | SM |
| OpenVLA-7B | S1 | S1 | S1 | S1 | S1 |

Each cell shows the fastest split tested. For ResNet-101, block numbers indicate how many residual blocks ran on the Jetson Nano. S1 marks the earliest visual split tested for each multimodal model.

**A later split helps when the transmission time saved outweighs the extra computation time.** For ResNet-101, the later splits send smaller feature maps. In Qwen2.5-VL-7B, the vision blocks preserve the feature dimensions until the patch merger (SM) reduces the payload. In OpenVLA-7B, later splits saved too little transmission time to justify the extra work on the robot. [See the model-specific split definitions on page 7.](https://arxiv.org/pdf/2611.11023v1#page=7)

## Experimental setup and demo

The camera-equipped rover uses a private 5G standalone network to identify a person wearing a black top and carrying a white backpack.

We tested five split points for **Qwen2.5-VL-7B** over private 5G. The split determines how much of the vision encoder runs on the rover’s Jetson AGX Xavier. The Jetson AGX Thor edge server runs the language decoder in every case.

- **S1** — Xavier sends features to Thor after the first 8 vision transformer blocks.
- **SM** — Xavier runs all 32 vision blocks and the patch merger, so it computes more locally and sends less data.

**C1, C2 and C3** label three wireless conditions measured as the rover moved away from the base station and returned. They are ordered by **communication latency at S1**, from lowest to highest. Communication latency is the HTTP round-trip time minus Thor’s processing time.

The [21-second demo](media/jetson-5g-demo.mp4?raw=true) shows the hardware and model placement, the rover scene at **00:07**, Thor’s inference output at **00:11** and the network dashboard at **00:15**. The dashboard tracks network round-trip time. The paper measures end-to-end inference separately.

<p align="center">
  <a href="media/jetson-5g-demo.mp4?raw=true"><img src="media/preview.webp" width="736" alt="A camera rover and a Jetson Thor identify a person over private 5G. The clip shows the hardware, the detection box, Thor logs and the network dashboard."></a>
  <br>
  <em>Jetson AGX Xavier on the rover · Private 5G · Jetson AGX Thor at the edge</em>
</p>

## When should the rover run more of Qwen2.5-VL-7B?

All times are in milliseconds per frame. Bold values mark the lowest end-to-end latency among all five splits.

| Condition | Communication at S1 | End-to-end at S1 | End-to-end at SM | Fastest split |
| :--- | ---: | ---: | ---: | :---: |
| C1 | 344.96 | **2,426.73** | 2,461.97 | S1 |
| C2 | 714.65 | 3,062.52 | **2,859.98** | SM |
| C3 | 2,362.33 | 5,957.38 | **4,834.09** | SM |

Under C1, the time saved in transmission and edge processing could not offset the extra work on Xavier. S1 finished **35.24 ms** sooner. Under C2 and C3, switching from S1 to SM reduced end-to-end latency by **6.61%** and **18.86%**, respectively.

**Latency and energy can favor different splits.** Under C1, S1 was fastest, while S4 (just before patch merging) used the least energy on Thor. Under C3, moving from S1 to SM also reduced Thor’s energy per frame from 46.45 J to 39.55 J (**14.85%**).

See [Test B, pp. 7–9](https://arxiv.org/pdf/2611.11023v1#page=7) for the experimental setup and [Table III, p. 8](https://arxiv.org/pdf/2611.11023v1#page=8) for measurements at all five split points.

## Set up the testbed

| Step | Read online | Download |
| --- | --- | --- |
| 1. Install the Jetson operating systems and check the versions on each board. | [English](docs/jetson-setup.md) · [中文](docs/jetson-setup.zh-CN.md) | [Bilingual DOCX](docs/jetson-setup-bilingual.docx?raw=true) |
| 2. Trace the 5G data path, check connectivity and send a test datagram. | [Private 5G guide](docs/private-5g.md) | [ZIP](docs/private-5g.zip?raw=true) |

The guides cover the four-Xavier, one-Thor platform. The demo features one rover. The ZIP contains the network guide in Markdown.

## Citation

If you use these materials, please cite the [arXiv preprint](https://arxiv.org/abs/2611.11023). The [archived PDF](paper/where-should-models-run.pdf) is version 1, submitted on 7 November 2026.

```bibtex
@article{sun2026should,
  title={Where Should Models Run? A Collaborative Inference Framework for Embodied Intelligence in 6G},
  author={Sun, Wanlu and Yuan, Zhenhui and Ji, Xiang and Han, Yi and Li, Qing and Zheng, Gan},
  journal={arXiv preprint arXiv:2611.11023},
  year={2026}
}
```
