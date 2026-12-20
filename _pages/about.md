---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>


# About

I am now a PhD student at <a href='https://bcmi.sjtu.edu.cn/'>BCMI</a>@Shanghai Jiao Tong University, advised by Prof. <a href='https://weilongzheng.github.io//'>Wei-Long Zheng</a>. I obtained my Bachelor degree from  College of Computer Science and Technology, Southeast University, supervised by <a href='https://cs.seu.edu.cn/dingding/main.htm'>Ding Ding</a>

Research Interests: My research centers on advancing Neural Decoding through the lens of Multimodal Learning, specifically focusing on the high-fidelity reconstruction of static imagery and dynamic video from EEG signals.



# 🔥 News
- *2026.12*:&nbsp; 🎉 🎉 Our paper *EntiNeuro* on multi-entity visual decoding from EEG has been accepted by ICLR 2027.
- *2026.04*:&nbsp; 🎉 🎉 Our paper *M-STAR* on multi-granularity EEG decoding has been accepted by CogSci 2026.
- *2026.01*:&nbsp; 🎉 🎉 Our paper *MindCine* on multimodal EEG-to-video reconstruction has been accepted by ICASSP 2026.
- *2025.06* :&nbsp;🎉🎉 Excellent Undergraduate Thesis Award in Southeast University!
- *2024.04*: &nbsp;🎉🎉 One paper is accepted by IEEE SMC24 for oral presentation!
- *2022.12*: &nbsp;🎉🎉 I win the National Scholarship (1%)!
  
<h1 id="-publications">📝 Publications as Project Lead</h1>

<p style="display: flex; flex-wrap: wrap; gap: 0.2em 1.4em; font-size: 0.88em; color: #526071;">
  <span>* Equal contribution</span>
  <span>† Corresponding author</span>
</p>

<div class='paper-box'>
  <div class='paper-box-image'>
    <div>
      <div class="badge">ICLR 2027</div>
      <img src='images/EntiNeuro.png' alt="EntiNeuro" width="100%">
    </div>
  </div>

  <div class='paper-box-text' markdown="1">

[EntiNeuro: Multi-Entity Visual Decoding and Video Reconstruction from EEG Signals](https://kevinzhou6.github.io/EntiNeuro/)

**Tian-Yi Zhou**\*, Zhuo-Xuan Du\*, Zhenghao Xiao\*, Xuan-Hao Liu, Bao-Liang Lu, Wei-Long Zheng†

<p>[<a href="https://kevinzhou6.github.io/EntiNeuro/">Project Page</a>] [<a href="https://kevinzhou6.github.io/EntiNeuro/assets/site/overview.mp4" id="entineuro-video-link" aria-haspopup="dialog" aria-controls="entineuro-player" aria-label="Video: EntiNeuro project overview, 36 seconds">Video</a>]</p>

  </div>
</div>


<div class='paper-box'>
  <div class='paper-box-image'>
    <div>
      <div class="badge">CogSci 2026</div>
      <img src='images/M-STAR.png' alt="EntiNeuro" width="100%">
    </div>
  </div>

  <div class='paper-box-text' markdown="1">

[Multi-Granularity EEG Decoding: Bridging Object-Background Semantics and Temporal Motion for Video Reconstruction](https://escholarship.org/content/qt0mq416k0/qt0mq416k0.pdf)

**Tian-Yi Zhou**\*, Zhenghao Xiao\*, Xuan-Hao Liu, Bao-Liang Lu, Wei-Long Zheng†


[[Paper](https://escholarship.org/content/qt0mq416k0/qt0mq416k0.pdf)]

  </div>
</div>

<div class='paper-box'>
  <div class='paper-box-image'>
    <div>
      <div class="badge">ICASSP 2026</div>
      <img src='images/MindCine.png' alt="EntiNeuro" width="100%">
    </div>
  </div>

  <div class='paper-box-text' markdown="1">

[MindCine: Multimodal EEG-to-Video Reconstruction with Large-Scale Pretrained Models](https://ieeexplore.ieee.org/document/11460466)

**Tian-Yi Zhou**\*, Xuan-Hao Liu\*, Bao-Liang Lu, Wei-Long Zheng†


[[Paper](https://ieeexplore.ieee.org/document/11460466)] [[Code](https://github.com/KevinZhou6/MindCine)]

  </div>
</div>

<div class='paper-box'>
  <div class='paper-box-image'>
    <div>
      <div class="badge">IEEE SMC 2024</div>
      <img src='images/SMC.png' alt="EntiNeuro" width="100%">
    </div>
  </div>

  <div class='paper-box-text' markdown="1">

[Study on the Influence of Embodied Avatars on Gait Parameters in Virtual Environments and Real World](https://ieeexplore.ieee.org/abstract/document/10831053)

**Tianyi Zhou**, Ding Ding†, Shengyu Wang, Chuhan Shi, Xiangyu Xu


[[Paper](https://ieeexplore.ieee.org/abstract/document/10831053)] [[Code](https://github.com/KevinZhou6/Gait-Analysis)]

  </div>
</div>

<!-- <div class='paper-box'><div class='paper-box-image'><div><div class="badge">CogSci 2026 (CCF-B)</div><img src='images/M-STAR.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">


[Multi-Granularity EEG Decoding: Bridging Object-Background Semantics and Temporal Motion for Video Reconstruction](https://escholarship.org/content/qt0mq416k0/qt0mq416k0.pdf)

**Tian-Yi Zhou**\*, Zhenghao Xiao\*, Xuan-Hao Liu, Bao-Liang Lu, Wei-Long Zheng†



- We propose the M-STAR, a bio-inspired framework leveraging cognitive semantic decomposition and anchor-guided motion modeling to establish a robust new baseline for EEG-to-video reconstruction.
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICASSP 2026 (CCF-B)</div><img src='images/MindCine.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[MindCine: Multimodal EEG-to-Video Reconstruction with Large-Scale Pretrained Models](https://ieeexplore.ieee.org/document/11460466)

**Tian-Yi Zhou**\*, Xuan-Hao Liu\*, Bao-Liang Lu, Wei-Long Zheng†


[**Project Page**](https://github.com/KevinZhou6/MindCine) <strong><span class='show_paper_citations' data='Hsxmwr0AAAAJ:'></span></strong>

- We propose MindCine, a novel video reconstruction framework that combines multimodal joint learning and a CausalSeq architecture to decode semantic and perceptual features from EEG.
- To address the challenge of data scarcity, we introduce a large-scale EEG model and leverage its strong feature learning capability to extract generic and robust EEG representations from limited data.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">IEEE SMC (CCF-C)</div><img src='images/SMC.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Study on the Influence of Embodied Avatars on Gait Parameters in Virtual Environments and Real World](https://ieeexplore.ieee.org/abstract/document/10831053)

**Tianyi Zhou**, Ding Ding, Shengyu Wang, Chuhan Shi, Xiangyu Xu


[**Project Page**](https://github.com/KevinZhou6/Gait-Analysis) <strong><span class='show_paper_citations' data='Hsxmwr0AAAAJ:'></span></strong>

- We developed a virtual environment simulation and gait detection system using VR and motion capture technology. This system can rapidly simulate various physical worlds in VEs and collect participants’ characteristics to create complete avatars that closely resemble the participants.
- To increase the sense of embodiment, we customize each participant with two complete avatars that look like them but differ in age. One is a same-age avatar and the other is an old-age avatar.
</div>
</div> -->

# 🤝 Collaborative Publications


- **MindCross: Fast New Subject Adaptation with Limited Data for Cross-subject Video Reconstruction from Brain Signals** [AAAI'2026](https://ojs.aaai.org/index.php/AAAI/article/view/38814)

  Xuan-Hao Liu, Yan-Kai Liu, **Tian-Yi Zhou**, Bao-Liang Lu, Wei-Long Zheng 

- **Replaying the Movie in Your Mind: Decoding Dynamic Visual Perception and Recall from EEG** [ICONIP'2026](https://arxiv.org/pdf/2610.13120v1)

  Zikai Fang\*, **Tian-Yi Zhou**\*, Xuan-Hao Liu, Yixi Li, Xiaoyu Xing, Yutong Pei, Bao-Liang Lu, Wei-Long Zheng 

# 🎖 Honors and Awards
- *2025.06* Excellent Undergraduate Thesis Award in Southeast University
- *2024.11* BiYaDi Scholarship in Southeast University
- *2023.11* Huawei Intelligent Base Scholarship in Southeast University
- *2023.09* Selected as a top academic student (3%) in Southeast University
- *2022.12* National Scholarship (1%)!
- *2022.11* Merit Student in Southeast University
- *2022.11* Zhishan Scholarship in Southeast University


# 📖 Educations
- *2025.09 - 2030.06*，Shanghai Jiao Tong University,  College of Computer Science and Technology.
- *2021.08 - 2025.05*, Southeast University, College of Computer Science and Technology.



