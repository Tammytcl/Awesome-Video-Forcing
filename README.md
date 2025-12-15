<div align=center>

# 🎨 Awesome Video Forcing 🚀

<p>

[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)
![papercount](https://img.shields.io/badge/paper_count-21-pink)
[![Maintenance](https://img.shields.io/badge/maintained%3F-yes-green.svg)](https://github.com/Naereen/StrapDown.js/graphs/commit-activity)
![GitHub stars](https://img.shields.io/github/stars/EPIC-Lab/Awesome-Diffusion-Acceleration-Cache.svg?style=social)

👐👐 If you would like to contribute to this repository, feel free to email me at `ljc.mytcl@gmail.com` ～ 👐👐

</p>

</div>

## 📚 <span id="head1"> *Repository Description* </span>

**Awesome Video Forcing** is a curated, actively maintained repository for research on **Video Forcing**—a family of approaches for **autoregressive / streaming long-video diffusion** and related sequential generative modeling paradigms.

The term *Forcing* here broadly refers to techniques that **reduce the train–test gap** and **stabilize long-horizon generation** by introducing structured feedback, history conditioning, memory modules, reward/constraint guidance, block-causal scheduling, or other mechanisms that “force” the model to stay consistent over time. This repository focuses on practical, paper-and-code oriented tracking of the field, making it easier to quickly compare methods and reproduce results.



Rather than being only a list of links, the goal is to serve as a **research playground**:
1) a structured paper list with quick entry points,  
2) in-depth readings and notes (key ideas, trade-offs, limitations),  
3) a discussion-and-experiment space for reproductions, ablations, and new variants.

**This repository is maintained by EPIC Lab at Shanghai Jiao Tong University**

## 📚 <span id="head1"> *Contents* </span>

- [Repository Description](#-repository-description-)
- [Contents](#-contents-)
- [Update News](#-update-news-)
- [How to Use This Repository](#-how-to-use-this-repository-)
- [Contributing](#-contributing-)
- [Papers](#-papers-)
- [License](#-license-)
- [Acknowledgments](#-acknowledgments-)


## 🔥 <span id="head1"> *Update News* </span>

- **`2025/12/15`** Updated the repository with 21 papers and code links on long-video generation and Video Forcing methods.



## 📌 <span id="head1"> *How to Use This Repository* </span>

- Start from the **Papers** section and use the Paper/Code links to quickly locate the original resources.
- Use this repo as a comparison sheet when reading: method design, inference schedule, memory strategy, and target setting (long video vs. infinite video vs. interactive).
- If you are implementing a baseline, check the **code links first** (when available) and then read the corresponding paper for details such as inference tricks, chunk sizes, and conditioning strategies.
- If you are exploring new ideas, use the repo as a **playground**:
  - reproduce a paper with minimal code,
  - test a new forcing strategy (history packing, reward shaping, block scheduling),
  - share negative results and insights via Issues/Discussions.

## 🤝 <span id="head1"> *Contributing* </span>

Contributions are very welcome! You can help by:
- adding new papers (with arXiv/venue info and code if available),
- fixing metadata (venue, author list, paper version),
- improving formatting / consistency across entries,
- writing short reading notes or implementation tips.

If you would like to contribute, feel free to open an **Issue / Pull Request / Discussion**, or email: `ljc.mytcl@gmail.com`.



## 📝 <span id="head1"> *Papers* </span>

### 2025

- **[1] Reward Forcing: Efficient Streaming Video Generation with Rewarded Distribution Matching Distillation**, -  
  *Lu, Yunhong; Zeng, Yanhong; Li, Haobo; Ouyang, Hao; Wang, Qiuyu; et al.*  
  [[Paper](https://arxiv.org/abs/2512.04678)] [[Code](https://github.com/JaydenLyh/Reward-Forcing)]

- **[2] Deep Forcing: Training-Free Long Video Generation with Deep Sink and Participative Compression**, -  
  *Yi, Jung; Jang, Wooseok; Cho, Paul Hyunbin; Nam, Jisu; Yoon, Heeji; et al.*  
  [[Paper](https://arxiv.org/abs/2512.05081)] [[Code](https://github.com/cvlab-kaist/DeepForcing)]

- **[3] Live Avatar: Streaming Real-time Audio-Driven Avatar Generation with Infinite Length**, -  
  *Huang, Yubo; Guo, Hailong; Wu, Fangtai; Zhang, Shifeng; Huang, Shijie; et al.*  
  [[Paper](https://arxiv.org/abs/2512.04677)] [[Code](https://github.com/Alibaba-Quark/LiveAvatar)]

- **[4] BlockVid: Block Diffusion for High-Quality and Consistent Minute-Long Video Generation**, -  
  *Inferix Team; Feng, Tianyu; Han, Yizeng; He, Jiahao; He, Yuanyu; et al.*  
  [[Paper](https://arxiv.org/abs/2511.22973)] [[Code](https://github.com/alibaba-damo-academy/Inferix)]

- **[5] Infinity-RoPE: Action-Controllable Infinite Video Generation Emerges From Autoregressive Self-Rollout**, -  
  *Yesiltepe, Hidir; Meral, Tuna Han Salih; Akan, Adil Kaan; Oktay, Kaan; Yanardag, Pinar.*  
  [[Paper](https://arxiv.org/abs/2511.20649)]

- **[6] Block Cascading: Training Free Acceleration of Block-Causal Video Models**, -  
  *Bandyopadhyay, Hmrishav; Pinnaparaju, Nikhil; Entezari, Rahim; Scott, Jim; Song, Yi-Zhe; et al.*  
  [[Paper](https://arxiv.org/abs/2511.20426)]

- **[7] MagicWorld: Interactive Geometry-driven Video World Exploration**, -  
  *Li, Guangyuan; Zheng, Siming; Xu, Shuolin; Chen, Jinwei; Li, Bo; et al.*  
  [[Paper](https://arxiv.org/abs/2511.18886)]

- **[8] MotionStream: Real-Time Video Generation with Interactive Motion Controls**, -  
  *Alex4727 et al.*  
  [[Paper](https://arxiv.org/abs/2511.01266)] [[Code](https://github.com/alex4727/motionstream)]

- **[9] Stable Video Infinity: Infinite-Length Video Generation with Error Recycling**, -  
  *Li, Wuyang; Pan, Wentao; Luan, Po-Chien; Gao, Yang; Alahi, Alexandre.*  
  [[Paper](https://arxiv.org/abs/2510.09212)] [[Code](https://github.com/vita-epfl/Stable-Video-Infinity)]

- **[10] Memory Forcing: Spatio-Temporal Memory for Consistent Scene Generation on Minecraft**, -  
  *Huang, Junchao; Hu, Xinting; Han, Boyao; Shi, Shaoshuai; Tian, Zhuotao; et al.*  
  [[Paper](https://arxiv.org/abs/2510.03198)] [[Code](https://github.com/Junchao-cs/Memory-Forcing)]

- **[11] Pack and Force Your Memory: Long-form and Consistent Video Generation**, -  
  *Wu, Xiaofei; Zhang, Guozhen; Xu, Zhiyong; Zhou, Yuan; Lu, Qinglin; et al.*  
  [[Paper](https://arxiv.org/abs/2510.01784)] [[Code](https://github.com/wuxiaofei01/PFVG)]

- **[12] Self-Forcing++: Towards Minute-Scale High-Quality Video Generation**, -  
  *Cui, Justin; Wu, Jie; Li, Ming; Yang, Tao; Li, Xiaojie; et al.*  
  [[Paper](https://arxiv.org/abs/2510.02283)] [[Code](https://github.com/justincui03/Self-Forcing-Plus-Plus)]

- **[13] Rolling Forcing: Autoregressive Long Video Diffusion in Real Time**, -  
  *Liu, Kunhao; Hu, Wenbo; Xu, Jiale; Shan, Ying; Lu, Shijian.*  
  [[Paper](https://arxiv.org/abs/2509.25161)] [[Code](https://github.com/TencentARC/RollingForcing)]

- **[14] LongLive: Real-time Interactive Long Video Generation**, -  
  *Yang, Shuai; Huang, Wei; Chu, Ruihang; Xiao, Yicheng; Zhao, Yuyang; et al.*  
  [[Paper](https://arxiv.org/abs/2509.22622)] [[Code](https://github.com/NVlabs/LongLive)]

- **[15] Geometry Forcing: Marrying Video Diffusion and 3D Representation for Consistent World Modeling**, NeurIPS 2025 NextVid Workshop.  
  *Wu, Haoyu; Wu, Diankun; He, Tianyu; Guo, Junliang; Ye, Yang; et al.*  
  [[Paper](https://arxiv.org/abs/2507.07982)] [[Code](https://github.com/CIntellifusion/GeometryForcing)]

- **[16] Self Forcing: Bridging the Train-Test Gap in Autoregressive Video Diffusion**, -  
  *Huang, Xun; Li, Zhengqi; He, Guande; Zhou, Mingyuan; Shechtman, Eli.*  
  [[Paper](https://arxiv.org/abs/2506.08009)] [[Code](https://github.com/guandeh17/Self-Forcing)]

- **[17] History-Guided Video Diffusion**, ICML 2025.  
  *Song, Kiwhan; Chen, Boyuan; Simchowitz, Max; Du, Yilun; Tedrake, Russ; Sitzmann, Vincent.*  
  [[Paper](https://arxiv.org/abs/2502.06764)] [[Code](https://github.com/kwsong0113/diffusion-forcing-transformer)]

### 2024

- **[18] From Slow Bidirectional to Fast Causal Video Generators**, CVPR 2025.  
  *Yin, Tianwei; Zhang, Qiang; Zhang, Richard; Freeman, William T.; Durand, Fredo; Shechtman, Eli; Huang, Xun.*  
  [[Paper](https://arxiv.org/abs/2412.07772v1)] [[Code](https://github.com/tianweiy/CausVid)]

- **[19] Diffusion Forcing: Next-token Prediction Meets Full-Sequence Diffusion**, NeurIPS 2024.  
  *Chen, Boyuan; Monsó, Diego Martí; Du, Yilun; Simchowitz, Max; Tedrake, Russ; Sitzmann, Vincent.*  
  [[Paper](https://arxiv.org/abs/2407.01392)] [[Code](https://github.com/buoyancy99/diffusion-forcing)]

- **[20] StreamingT2V: Consistent, Dynamic, and Extendable Long Video Generation from Text**, CVPR 2025.  
  *Henschel, Roberto; Khachatryan, Levon; Hayrapetyan, Daniil; Poghosyan, Hayk; Tadevosyan, Vahram; et al.*  
  [[Paper](https://arxiv.org/abs/2403.14773)] [[Code](https://github.com/Picsart-AI-Research/StreamingT2V)]

- **[21] FIFO-Diffusion: Generating Infinite Videos from Text without Training**, NeurIPS 2024.  
  *Kim, Jihwan; Kang, Junoh; Choi, Jinyoung; Han, Bohyung.*  
  [[Paper](https://arxiv.org/abs/2405.11473)] [[Code](https://github.com/jjihwan/FIFO-Diffusion_public)]

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments



Thanks to the authors and open-source contributors who make long-horizon and real-time video generation research reproducible.
This repository is inspired by the broader **Awesome List** community and aims to provide a clean, up-to-date entry point for the Video Forcing line of work.