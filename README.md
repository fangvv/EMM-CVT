# EMM-CVT

[![License: MITNC-1.1](https://img.shields.io/badge/License-MITNC--1.1-red.svg)](LICENSE)

![Motivation: raw video vs. compressed-domain processing](motivation.gif)

*Figure 1: Raw video (top) requires full decoding and dense processing, whereas compressed-domain recognition (bottom) directly exploits sparse RGB frames, motion vectors, and residuals, achieving far lower computational cost.*

This is the source code for our paper: **EMM-CVT: An Efficient Multi-Modal Vision Transformer for compressed video action recognition**. A brief introduction of this work is as follows:

Compressed video action recognition offers a promising alternative to raw video-based approaches by leveraging motion vectors, residuals, and sparsely sampled RGB frames directly from compressed streams. This paradigm greatly reduces the need for full-frame decoding, enabling efficient inference in practical settings. However, existing methods often overlook the heterogeneous nature of compressed modalities and rely on dense tokenization and naive fusion strategies, leading to excessive computational cost and suboptimal feature integration due to modality noise and redundancy. To address these limitations, we propose the Efficient Multi-Modal Compressed Vision Transformer (EMM-CVT), a dual-stream architecture that separately encodes RGB and motion information while enabling global cross-modal interaction via a Global Multi-Modal Fusion (GMMF) module. To further reduce overhead and enhance representation quality, we introduce two lightweight modules: Dynamic Spatial Token Pruning (DSTP), which selectively removes redundant tokens based on modality-specific importance, and Local Cross-Modal Augmentation (LCMA), which enhances the retained tokens by introducing lightweight cross-modal context tokens. Extensive experiments on HMDB-51, UCF-101, and Kinetics-400 demonstrate that EMM-CVT achieves a favorable accuracy-efficiency trade-off and competitive performance compared with existing compressed-video recognition methods.

压缩视频动作识别通过直接利用压缩流中的运动矢量、残差以及稀疏采样的 RGB 帧，为基于原始视频的方法提供了一种有前景的替代方案。这一范式极大地减少了全帧解码的需求，从而在实际场景中实现了高效推理。然而，现有方法往往忽视了压缩模态的异构性，依赖稠密 token 化和简单的融合策略，导致计算开销过大，且由于模态噪声和冗余而特征整合欠佳。为解决这些局限，我们提出了高效多模态压缩视觉 Transformer（EMM-CVT），一种双流架构，分别编码 RGB 和运动信息，并通过全局多模态融合（GMMF）模块实现全局跨模态交互。为进一步降低开销并提升表示质量，我们引入了两个轻量级模块：动态空间 Token 剪枝（DSTP），基于模态特定重要性选择性地移除冗余 token；局部跨模态增强（LCMA），通过引入轻量级跨模态上下文 token 来增强保留的 token。在 HMDB-51、UCF-101 和 Kinetics-400 上的大量实验表明，EMM-CVT 与现有压缩视频识别方法相比，实现了更优的精度-效率权衡和具有竞争力的性能。

![Overview of the proposed EMM-CVT](overview.png)

*Figure 2: Overview of the proposed EMM-CVT framework.*

![Visualization of attention maps](visualization.png)

*Figure 3: Visualization comparison with existing methods.*

## ⭐ Star

**If you find this work useful for your research, please consider giving this repository a ⭐ star. Your support is greatly appreciated!**

## Citation

```
@article{WEN2027115181,
title = {EMM-CVT: An Efficient Multi-Modal Vision Transformer for compressed video action recognition},
journal = {Pattern Recognition},
volume = {183},
pages = {115181},
year = {2027},
issn = {0031-3203},
doi = {10.1016/j.patcog.2026.115181},
url = {https://www.sciencedirect.com/science/article/pii/S0031320326021448},
author = {Hong Wen and Bing Li and Liang Qian and Haoyuan Li and Weiwei Fang and Qing Guo},
keywords = {Action recognition, Compressed video, Vision transformer, Multi-Modal Fusion, Efficient AI}
}
```

This work has been published by Pattern Recognition (vol. 183, pp. 115181, 2027). Click [here](https://doi.org/10.1016/j.patcog.2026.115181) for our paper. Source code and data will be made available on request.
