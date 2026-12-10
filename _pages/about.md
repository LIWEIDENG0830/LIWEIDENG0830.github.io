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

I am currently a Postdoc in the Department of Computer Science at Aalborg University (AAU). I obtained my PhD degree at [School of Computer Science and Engineering](https://www.scse.uestc.edu.cn/), [University of Electronic Science and Technology of China](https://www.uestc.edu.cn/), supervised by Prof. [Kai Zheng](https://zheng-kai.com/) and Prof. [Yan Zhao](https://yan20191113.github.io) in 2025. Previously, I received my M.E. and B.E. degree from University of Electronic Science and Technology of China and Taiyuan University of Technology in 2021 and 2018, respectively. 

<!-- 
I'm a fourth year PhD candidate at [School of Computer Science and Engineering](https://www.scse.uestc.edu.cn/), [University of Electronic Science and Technology of China](https://www.uestc.edu.cn/), supervised by Prof. [Kai Zheng](https://zheng-kai.com/). Moreover, I am co-supervised by Dr. [Yan Zhao](https://yan20191113.github.io), an Associate Professor at Aalborg University. Previously, I received my M.E. and B.E. degree from University of Electronic Science and Technology of China and Taiyuan University of Technology in 2018 and 2021, respectively. 
-->

My research interests mainly lie in **spatio-temporal data management and mining**, with a particular focus on:

- **Trajectory Computing:** trajectory representation, similarity learning, and similarity search. [[PVLDB'26](#paper-pvldb26-lbtrajrep)] [[ICDE'25](#paper-icde25-simsub)] [[ICDE'24](#paper-icde24-trajhash)] [[CIKM'22](#paper-cikm22-cltsim)]
- **Spatial Crowdsourcing:** task recommendation and assignment in spatial crowdsourcing. [[ICDE'24](#paper-icde24-taskrec)] [[TOIS](#paper-tois-adataskrec)]
- **High-Dimensional Similarity Search:** efficient approximate nearest-neighbor search. [[PVLDB'25](#paper-pvldb25-dade)] [[ICDE'25](#paper-icde25-cann)]


<!-- 
My research interest includes neural machine translation and computer vision. I have published more than 100 papers at the top international AI conferences with total <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'>google scholar citations <strong><span id='total_cit'>260000+</span></strong></a> (You can also use google scholar badge <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>). 
<a href='https://scholar.google.com/citations?user=IjStiDYAAAAJ'><img src="https://img.shields.io/endpoint?logo=Google%20Scholar&url=https%3A%2F%2Fcdn.jsdelivr.net%2Fgh%2Fliweideng0830%2Fliweideng0830.github.io@google-scholar-stats%2Fgs_data_shieldsio.json&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>
-->

<!-- 
<font color="red"> Currently, I am looking for a job. If you are interested, please feel free to contact me via email denglw0830@gmail.com.</font>
-->

# 🔥 News
- *2026.12*: &nbsp;🎉🎉 One paper is accepted by TMC.
- *2026.11*: &nbsp;🎉🎉 Our workshop proposal is accepted by DASFAA. We will organize [The 13th International Workshop on Big Data Management and Service](https://liweideng0830.github.io/DBMS2027-DASFAA-Workshop/) at DASFAA 2027, Shenyang, China.
- *2026.09*: &nbsp;🎉🎉 Two papers on trajectory dataset condensation and dynamic ANN search are accepted by ICDE 2027.
- *2026.08*: &nbsp;🎉🎉 One paper is accepted by CIKM 2026.
- *2026.08*: &nbsp;🎉🎉 One paper is accepted by PVLDB 2026.
- *2026.05*: &nbsp;🎉🎉 I was invited as Proceedings Chair of [ADC 2026](https://adc-conference.github.io/2026/organisation). 
- *2026.04*: &nbsp;🎉🎉 Our workshop proposal is accepted by ICDM. We will organize the [Human Dynamics and Mobility Analytics in Agentic AI Era](https://liweideng0830.github.io/hdai2026-ICDM-workshop/) at ICDM 2026, Shenyang, China.
- *2026.02*: &nbsp;🎉🎉 One paper is accepted by ICDE.
- *2026.01*: &nbsp;🎉🎉 One paper is accepted by ICLR.
- *2025.12*: &nbsp;🎉🎉 One paper is accepted by TKDE.
- *2025.10*: &nbsp;🎉🎉 One paper is accepted by ICDE.
- *2025.08*: &nbsp;🎉🎉 One paper is accepted by CIKM.


<!--
- *2025.07*: &nbsp;🎉🎉 Best paper award at ICML workshop on ML4Wireless.
- *2025.06*: &nbsp;🎉🎉 We release our survey of spatio-temporal foundation models on Arxiv. 
- *2025.06*: &nbsp;🎉🎉 One paper is accepted by ICML workshop on ML4Wireless. 
- *2025.03*: &nbsp;🎉🎉 Two papers are accepted by ICDE 2025. 
- *2025.01*: &nbsp;🎉🎉 One paper is accepted by WWW 2025. 
- *2024.11*: &nbsp;🎉🎉 One paper is accepted by ICDE 2025. 
- *2024.11*: &nbsp;🎉🎉 One paper is accepted by KDD 2025. 
- *2024.11*: &nbsp;🎉🎉 One paper is accepted by PVLDB 2025. 
- *2024.10*: &nbsp;🎉🎉 One paper is accepted by PVLDB 2025. 
- *2024.05*: &nbsp;🎉🎉 One paper is accepted by KDD 2024.
- *2023.11*: &nbsp;🎉🎉 Three papers are accepted by ICDE 2024.
-->

# 🧩 Workshops

1. <span style="color:blue">[ICDM 2026]</span> **Liwei Deng**, Jiaxing Shen, Hao Miao, Yu Yang, Yan Zhao, Tianfu Wang, Elliott Wen, Huan Li, Xin Li, Fuliang Li, Kai Zheng. [Human Dynamics and Mobility Analytics in Agentic AI Era](https://liweideng0830.github.io/hdai2026-ICDM-workshop/). Shenyang, China. <span style="color:red">**(Core A*, CCF B)**</span>
2. <span style="color:blue">[DASFAA 2027]</span> **Liwei Deng**, Yan Zhao, Xiaoling Wang, Kai Zheng. [The 13th International Workshop on Big Data Management and Service](https://liweideng0830.github.io/DBMS2027-DASFAA-Workshop/). Shenyang, China. <span style="color:red">**(Core B, CCF B)**</span>

# 📝 Publications <a href="https://scholar.google.com/citations?user=IjStiDYAAAAJ&hl=en" target="_blank" rel="noopener noreferrer" class="scholar-citation-badge"><img src="https://img.shields.io/endpoint?logo=Google%20Scholar&url=https%3A%2F%2Fcdn.jsdelivr.net%2Fgh%2FLIWEIDENG0830%2FLIWEIDENG0830.github.io%40google-scholar-stats%2Fgs_data_shieldsio.json&labelColor=f6f6f6&color=9cf&style=flat&label=citations" alt="Google Scholar citations"></a>

<!-- 
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2016</div><img src='images/500x300.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Deep Residual Learning for Image Recognition](https://openaccess.thecvf.com/content_cvpr_2016/papers/He_Deep_Residual_Learning_CVPR_2016_paper.pdf)

**Kaiming He**, Xiangyu Zhang, Shaoqing Ren, Jian Sun

[**Project**](https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=DhtAFkwAAAAJ&citation_for_view=DhtAFkwAAAAJ:ALROH1vI_8AC) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
</div>
</div>

- [Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet](https://github.com), A, B, C, **CVPR 2020**
-->

**Selected Conference Papers**

1. <span style="color:blue">[ICDE 2027]</span> Ximu Zeng, Xijie Lin, **Liwei Deng**, Shiyuan Deng, Ran Xu, Han Su, Kai Zheng. D-LIRA: Budgeted Maintenance for Learned Partition Pruning in Dynamic ANN Search. <span style="color:red">**(Core A*, CCF A)**</span>
2. <span style="color:blue">[ICDE 2027]</span> Yupu Zhang, **Liwei Deng <sup>#</sup>**, Hao Miao, Ximu Zeng, Yan Zhao, Kai Zheng <sup>#</sup>. TrajDC: Efficient Trajectory Similarity Learning with Length-Adaptive Dataset Condensation. <span style="color:red">**(Core A*, CCF A)**</span>
3. <span style="color:blue">[CIKM 2026]</span> Zixuan Liu, Zhichen Lai, **Liwei Deng**, Hao Miao, Qingying Yu, Chao Li, Lei Jia and Yan Zhao. OSTAR: Online Anomalous Sub-trajectory Detection via Topology-Aware Autoregressive Reasoning. <span style="color:red">**(Core A, CCF B)**</span>
4. <span id="paper-pvldb26-lbtrajrep" class="paper-anchor"></span><span style="color:blue">[PVLDB 2026]</span> **Liwei Deng<sup></sup>**, Haotian Meng, Yupu Zhang, Yan Zhao, Torben Bach Pedersen, Kai Zheng, Christian S. Jensen. Using Lower-Bound Representations for Trajectory Similarity Learning. \[[Arxiv](https://arxiv.org/abs/2608.01039)\] \[[code](https://github.com/LIWEIDENG0830/LB-TrajRep)\] <span style="color:red">**(Core A*, CCF A)**</span>
5. <span style="color:blue">[ICDE 2026]</span> Banglie Yang <sup>+</sup>, **Liwei Deng <sup>+</sup>**, Cheng Dai, Kai Zheng. Data-Segmentation Prompt based Continual Learning Framework for Online Spatio-Temporal Prediction. <span style="color:red">**(Core A*, CCF A)**</span>
6. <span style="color:blue">[ICLR 2026]</span> Tianfu Wang, **Liwei Deng<sup>#</sup>**, Xi Chen, Junyang Wang, Huiguo He, Zhengyu Hu, Wei Wu, Leilei Ding, Qilin Fan, Hui Xiong<sup>#</sup>. Virne: A Comprehensive Benchmark for RL-based Network Resource Allocation in NFV. \[[Paper](
https://arxiv.org/abs/2507.19234)\] \[[code](https://github.com/GeminiLight/virne)\] <span style="color:red">**(Core A*, CCF A)**</span>
7. <span style="color:blue">[ICDE 2026]</span> Yuyang Xia, Zibo Liang, **Liwei Deng**, Yan Zhao, Han Su, Kai Zheng. Energy-Efficient Autonomous Driving with Adaptive Perception and Robust Decision. \[[Paper](
https://arxiv.org/abs/2510.25205)\] \[[code](https://github.com/xiayuyang/Ene_AD_ICDE)\] <span style="color:red">**(Core A*, CCF A)**</span>
8. <span style="color:blue">[CIKM 2025]</span> Yongfu Fan, Jin Chen, Yangzixuan Jiao, Ximu Zeng, **Liwei Deng**, Kai Zheng. Enhancing Multi-Behavior Sequential Recommenders with Behavior-Aware Regularization. \[[Paper](
https://dl.acm.org/doi/abs/10.1145/3746252.3761069)\] <span style="color:red">**(Core A, CCF B)**</span>
9. <span style="color:blue">[ICML Workshop on ML4Wireless]</span> Tianfu Wang, Long Yang, Chao Wang, Chuan Qin, **Liwei Deng**, Li Shen, Hui Xiong. Towards Constraint-aware Learning for Resource Allocation in NFV-enabled Networks. \[[Paper](
https://arxiv.org/abs/2410.22999)\] \[[code](https://github.com/GeminiLight/conal-vne)\] **(Best Paper Award)**
10. <span style="color:blue">[ICDE 2025]</span> Ximu Zeng, Jianxing Lin, **Liwei Deng**, Yuchen Fang, Yan Zhao, Kai Zheng. Optimizing Multi-Center Collaboration for Task Assignment in Spatial Crowdsoucing. \[[Paper](https://www.computer.org/csdl/proceedings-article/icde/2025/360300c838/26FZBfKk932)\] <span style="color:red">**(Core A*, CCF A)**</span>
11. <span id="paper-icde25-cann" class="paper-anchor"></span><span style="color:blue">[ICDE 2025]</span> **Liwei Deng**, Penghao Chen, Ximu Zeng, Yuchen Fang, Jin Chen, Yan Zhao. Towards Accurate Distance Estimation for Distribution-Aware c-ANN Search. \[[Paper](https://ieeexplore.ieee.org/abstract/document/11113107)\] \[[code](https://github.com/Ur-Eine/distribution-aware-LSH)\] <span style="color:red">**(Core A*, CCF A)**</span>
12. <span style="color:blue">[WWW 2025]</span> Ximu Zeng, **Liwei Deng**, Penghao Chen, Xu Chen, Han Su, Kai Zheng. LIRA: A Learning-based Query-aware Parition Framework for Large-scale ANN Search. \[[Paper](https://dl.acm.org/doi/abs/10.1145/3696410.3714633?casa_token=veHXHi0zmsIAAAAA:B19S74JpYy2MhSa-8fzsORc295L9xw2O5ssoapyflm25a0wAAyHNrwMDl1xugzwDcNISEtswvR15KQ)\] \[[code](https://github.com/SimoneZeng/LIRA-ANN-search)\] <span style="color:red">**(Core A*, CCF A)**</span>
13. <span id="paper-icde25-simsub" class="paper-anchor"></span><span style="color:blue">[ICDE 2025]</span> **Liwei Deng**, Fei Wang, Tianfu Wang, Yan Zhao, Yuyang Xia, Kai Zheng. Exact and Efficient Similar Subtrajectory Search: Integrating Constraints and Simplification. \[[Paper](https://www.computer.org/csdl/proceedings-article/icde/2025/360300b056/26FZzLJapIk)\] \[[code](https://github.com/LIWEIDENG0830/SimSub-DP)\] <span style="color:red">**(Core A*, CCF A)**</span>
14. <span style="color:blue">[KDD 2025]</span> Yuchen Fang, Yuxuan Liang, Bo Hui, Zezhi Shao, **Liwei Deng**, Xu Liu, Xinke Jiang, Kai Zheng. Efficient Large-Scale Traffic Forecasting with Transformers: A Spatial Data Management Perspective. \[[Arxiv](https://arxiv.org/abs/2412.09972)\] \[[code](https://github.com/LMissher/PatchSTG)\] <span style="color:red">**(Core A*, CCF A)**</span>
15. <span id="paper-pvldb25-dade" class="paper-anchor"></span><span style="color:blue">[PVLDB 2025]</span> **Liwei Deng**, Penghao Chen, Ximu Zeng, Tianfu Wang, Yan Zhao, Kai Zheng. Efficient Data-aware Distance Comparison Operations for High-Dimensional Approximate Nearest Neighbor Search. \[[Arxiv](https://arxiv.org/abs/2411.17229)\] \[[code](https://github.com/Ur-Eine/DADE)\] <span style="color:red">**(Core A*, CCF A)**</span>
16. <span style="color:blue">[PVLDB 2025]</span> **Liwei Deng**, Tianfu Wang, Yan Zhao, Kai Zheng. MILLION: A General Multi-Objective Framework with Controllable Risk for Portfolio Management. \[[Arxiv](https://arxiv.org/abs/2412.03038)\] \[[code](https://github.com/LIWEIDENG0830/MILLION)\] <span style="color:red">**(Core A*, CCF A)**</span>
17. <span style="color:blue">[KDD 2024]</span> Tianfu Wang, **Liwei Deng**, Chao Wang, Jianxun Lian, Yue Yan, Nicholas Jing Yuan, Qi Zhang, Hui Xiong. COMET: NFT Price Prediction with Wallet Profiling. \[[Paper](https://dl.acm.org/doi/abs/10.1145/3637528.3671621)\] <span style="color:red">**(Core A*, CCF A)**</span>
18. <span id="paper-icde24-taskrec" class="paper-anchor"></span><span style="color:blue">[ICDE 2024]</span> **Liwei Deng**, Yan Zhao, Yue Cui, Yuyang Xia, Jin Chen, Kai Zheng. Task Recommendation in Spatial Crowdsourcing: A Trade-Off Between Diversity and Coverage. \[[Paper](https://ieeexplore.ieee.org/abstract/document/10597886)\] <span style="color:red">**(Core A*, CCF A)**</span>
19. <span id="paper-icde24-trajhash" class="paper-anchor"></span><span style="color:blue">[ICDE 2024]</span> **Liwei Deng**, Yan Zhao, Jin Chen, Shuncheng Liu, Yuyang Xia, Kai Zheng. Learning to Hash for Trajectory Similarity Computation and Search. \[[Paper](https://ieeexplore.ieee.org/abstract/document/10597836)\] <span style="color:red">**(Core A*, CCF A)**</span>
20. <span style="color:blue">[ICDE 2024]</span> Yuyang Xia, Shuncheng Liu, Quanlin Yu, **Liwei Deng**, You Zhang, Han Su, Kai Zheng. Parameterized Decision-Making with Multi-Modality Perception for Autonomous Driving. \[[Paper](https://ieeexplore.ieee.org/abstract/document/10597785)\] \[[code](https://github.com/xiayuyang/AUTO)\] <span style="color:red">**(Core A*, CCF A)**</span>
21. <span style="color:blue">[ACL 2023]</span> Hao Sun, Yang Li, **Liwei Deng**, Bowen Li, Binyuan Hui, Binhua Li, Yunshi Lan, Yan Zhang, Yongbin Li. History semantic graph enhanced conversational KBQA with temporal information modeling. \[[Paper](https://aclanthology.org/2023.acl-long.195/)\] \[[code](https://github.com/sunhaonlp/HSGE)\] <span style="color:red">**(Core A*, CCF A)**</span>
22. <span style="color:blue">[DASFAA 2023]</span> **Liwei Deng**, Yan Zhao, Hao Sun, Changjie Yang, Jiandong Xie, Kai Zheng. Fusing Local and Global Mobility Patterns for Trajectory Recovery. \[[Paper](https://link.springer.com/chapter/10.1007/978-3-031-30637-2_29)\] <span style="color:red">**(Core B, CCF B)**</span>
23. <span style="color:blue">[DASFAA 2023]</span> Yupu Zhang, **Liwei Deng**, Yan Zhao, Jin Chen, Jiandong Xie, Kai Zheng. SimiDTR: Deep Trajectory Recovery with Enhanced Trajectory Similarity. **(Best Student Paper Award Runner Up)** \[[Paper](https://link.springer.com/chapter/10.1007/978-3-031-30637-2_28)\] <span style="color:red">**(Core B, CCF B)**</span>
24. <span style="color:blue">[WSDM 2023]</span> **Liwei Deng**, Hao Sun, Yan Zhao, Shuncheng Liu, Kai Zheng. S2tul: A semi-supervised framework for trajectory-user linking. \[[Paper](https://dl.acm.org/doi/abs/10.1145/3539597.3570410)\] \[[code](https://github.com/LIWEIDENG0830/S2TUL)\] <span style="color:red">**(Core A*, CCF B)**</span>
25. <span style="color:blue">[WSDM 2023]</span> Xuanhao Chen, **Liwei Deng**, Yan Zhao, Kai Zheng. Adversarial autoencoder for unsupervised time series anomaly detection and interpretation. \[[Paper](https://dl.acm.org/doi/abs/10.1145/3539597.3570371)\] <span style="color:red">**(Core A*, CCF B)**</span>
26. <span style="color:blue">[CIKM 2022]</span> Jiaxin Liu, **Liwei Deng**, Hao Miao, Yan Zhao, Kai Zheng. Task assignment with federated preference learning in spatial crowdsourcing. \[[Paper](https://dl.acm.org/doi/abs/10.1145/3511808.3557465)\] <span style="color:red">**(Core A, CCF B)**</span>
27. <span id="paper-cikm22-cltsim" class="paper-anchor"></span><span style="color:blue">[CIKM 2022]</span> **Liwei Deng**, Yan Zhao, Zidan Fu, Hao Sun, Shuncheng Liu, Kai Zheng. Efficient trajectory similarity computation with contrastive learning. \[[Paper](https://dl.acm.org/doi/abs/10.1145/3511808.3557308)\] \[[code](https://github.com/LIWEIDENG0830/CL-TSim)\] <span style="color:red">**(Core A, CCF B)**</span>
28. <span style="color:blue">[CIKM 2022]</span> Shuncheng Liu, Xu Chen, Ziniu Wu, **Liwei Deng**, Han Su, Kai Zheng. HeGA: heterogeneous graph aggregation network for trajectory prediction in high-density traffic. \[[Paper](https://dl.acm.org/doi/abs/10.1145/3511808.3557345)\] <span style="color:red">**(Core A, CCF B)**</span>
29. <span style="color:blue">[KDD 2022]</span> Jin Chen, Guanyu Ye, Yan Zhao, Shuncheng Liu, **Liwei Deng**, Xu Chen, Rui Zhou, Kai Zheng. Efficient join order selection learning with graph-based representation. \[[Paper](https://dl.acm.org/doi/abs/10.1145/3534678.3539303)\] <span style="color:red">**(Core A*, CCF A)**</span>
30. <span style="color:blue">[MDM 2022]</span> Dazhuo Qiu, Yihao Wang, Yan Zhao, **Liwei Deng**, Kai Zheng. CityCross: Transferring Attention-based Knowledge for Location-based Advertising Recommendation. **(Best Industry, Systems and Apps Award)** \[[Paper](https://ieeexplore.ieee.org/abstract/document/9861107)\] <span style="color:red">**(Core B, CCF C)**</span>
31. <span style="color:blue">[WWW 2022]</span> Yan Zhao, Xuanhao Chen, **Liwei Deng**, Tung Kieu, Chenjuan Guo, Bin Yang, Kai Zheng, Christian S Jensen. Outlier detection for streaming task assignment in crowdsourcing. In WWW 2022. \[[Paper](https://dl.acm.org/doi/abs/10.1145/3485447.3512067)\] <span style="color:red">**(Core A*, CCF A)**</span>
32. <span style="color:blue">[CIKM 2021]</span> Hao Sun <sup>+</sup>, Changjie Yang <sup>+</sup>, **Liwei Deng <sup>+</sup>**, Fan Zhou, Feiteng Huang, Kai Zheng. Periodicmove: Shift-aware human mobility recovery with graph neural network. \[[Paper](https://dl.acm.org/doi/abs/10.1145/3459637.3482284)\] \[[code](https://github.com/sunhaonlp/PeriodicMove)\] <span style="color:red">**(Core A, CCF B)**</span>
33. <span style="color:blue">[VLDB 2021]</span> Yue Cui, Kai Zheng, Dingshan Cui, Jiandong Xie, **Liwei Deng**, Feiteng Huang, Xiaofang Zhou. METRO: a generic graph neural network framework for multivariate time series forecasting. \[[Paper](https://dl.acm.org/doi/abs/10.14778/3489496.3489503)\] <span style="color:red">**(Core A*, CCF A)**</span>
34. <span style="color:blue">[ICDE 2021]</span> Xuanhao Chen, **Liwei Deng**, Feiteng Huang, Chengwei Zhang, Zongquan Zhang, Yan Zhao, Kai Zheng. Daemon: Unsupervised anomaly detection and interpretation for multivariate time series. \[[Paper](https://ieeexplore.ieee.org/abstract/document/9458835)\] <span style="color:red">**(Core A*, CCF A)**</span>
35. <span style="color:blue">[DASFAA 2021]</span> Hao Sun, Zijian Wu, Yue Cui, **Liwei Deng**, Yan Zhao, Kai Zheng. Personalized dynamic knowledge-aware recommendation with hybrid explanations. \[[Paper](https://link.springer.com/chapter/10.1007/978-3-030-73200-4_10)\] <span style="color:red">**(Core B, CCF B)**</span>
36. <span style="color:blue">[KDD 2019]</span> Yue Cui, **Liwei Deng**, Yan Zhao, Bin Yao, Vincent W Zheng, Kai Zheng. Hidden poi ranking with spatial crowdsourcing. \[[Paper](https://dl.acm.org/doi/abs/10.1145/3292500.3330844)\] <span style="color:red">**(Core A*, CCF A)**</span>

**Selected Journal Papers**
1. <span style="color:blue">[TMC]</span> Tianfu Wang, Xichong Zhang, Qilin Fan, Chao Wang, Chuan Qin, **Liwei Deng**, Junyang Wang, Wei Wu, Zhengyu Hu, Li Shen, Hui Xiong. CONAL: Towards Constraint-aware Learning for Resource Allocation in NFV-enabled Networks. <span style="color:red">**(Core A*, CCF A)**</span>
2. <span style="color:blue">[TKDE]</span> Yuchen Fang, Hao Miao, Yuxuan Liang, **Liwei Deng**, Yue Cui, Ximu Zeng, Yuyang Xia, Yan Zhao, Torben Bach Pedersen, Christian S. Jensen, Xiaofang Zhou, Kai Zheng. Unreveling Spatio-Temporal Foundation Models via the Pipeline Lens: A Comprehensive Review. \[[Paper](https://arxiv.org/abs/2506.01364)\] \[[Github](https://github.com/LMissher/Awesome-Spatio-Temporal-Foundation-Models)\] <span style="color:red">**(Core A*, CCF A)**</span>
3. <span style="color:blue">[VLDBJ]</span> Yan Zhao, Kai Zheng, Ziwei Wang, **Liwei Deng**, Bin Yang, Torben Bach Pedersen, Christian S Jensen, Xiaofang Zhou. Coalition-based task assignment with priority-aware fairness in spatial crowdsourcing. \[[Paper](https://link.springer.com/article/10.1007/s00778-023-00802-3)\] <span style="color:red">**(Core A*, CCF A)**</span>
4. <span id="paper-tois-adataskrec" class="paper-anchor"></span><span style="color:blue">[TOIS]</span> Yan Zhao <sup>+</sup>, **Liwei Deng <sup>+</sup>**, Kai Zheng. AdaTaskRec: An adaptive task recommendation framework in spatial crowdsourcing. \[[Paper](https://dl.acm.org/doi/full/10.1145/3593582)\] <span style="color:red">**(Core A*, CCF A)**</span>
5. <span style="color:blue">[TIST]</span> **Liwei Deng**, Hao Sun, Rui Sun, Yan Zhao, Han Su. Efficient and effective similar subtrajectory search: a spatial-aware comprehension approach. \[[Paper](https://dl.acm.org/doi/full/10.1145/3456723)\]
6. <span style="color:blue">[WWWJ]</span> Xuanhao Chen, **Liwei Deng**, Yan Zhao, Xiaofang Zhou, Kai Zheng. Community-based influence maximization in location-based social network. In WWWJ. \[[Paper](https://link.springer.com/article/10.1007/s11280-021-00935-x)\] <span style="color:red">**(Core A, CCF B)**</span>

<!-- 
**Working Papers**
1. **Liwei Deng**, Penghao Chen, Ximu Zeng, Tianfu Wang, Yan Zhao, Kai Zheng. Accelerating Distance Comparison Operation for Maximum Inner Product Search. In KDD 2025. 

**Working Papers**
4. Yuyang Xia, Xu Chen, Shuncheng Liu, Zibo Liang, **Liwei Deng**, Han Su, Kai Zheng. TRADE: Collaborative Configuration Tuning for Efficient Cross-camera Video Processing.
5. Ke Fang, Qilin Fan, Tianfu Wang, **Liwei Deng**, Chao Chen, Xiuhua Li. Beyond Correlation: A Causal Graph Approach to Fair and Stable Federated Traffic Forecasting.
6. Tianfu Wang, Qilin Fan, Chao Wang, Chuan Qin, **Liwei Deng**, Junyang Wang, Wei Wu, Zhengyu Hu, Li Shen, Hui Xiong. CONAL: Towards Constraint-aware Learning for Resource Allocation in NFV-enabled Networks. \[[Paper](https://arxiv.org/abs/2410.22999)\] \[[code](https://github.com/GeminiLight/conal-vne)\]
8. Ximu Zeng, **Liwei Deng**, Huan Li, Yan Zhao, Kai Zheng. Optimizing Joint Drone-Worker Task Assignment in Spatial Crowdsourcing.
9. Yan Zhao, **Liwei Deng**, Xuanhao Chen, Chenjuan Guo, Bin Yang, Tung Kieu, Feiteng Huang, Torben Bach Pedersen, Kai Zheng, Christian S Jensen. A comparative study on unsupervised anomaly detection for time series: Experiments and analysis. Arxiv Preprint 2022. \[[Paper](https://arxiv.org/abs/2209.04635)\]
-->

**Note**: <sup>#</sup> and <sup>+</sup> indicate the corresponding author and co-first author

# 📖 Educations
- *2014.09 - 2018.06*, Taiyuan University of Technology, Bachelor
  - Information and Computing Science, School of Mathematics
- *2018.09 - 2021.06*, University of Electronic Science and Technology of China, Master
  - Computer Technology, School of Computer Science and Engineering
- *2021.09 - 2025.06*, University of Electronic Science and Technology of China, Ph.D.
  - Computer Science and Technology, School of Computer Science and Engineering

# 💻 Work Experience

- *2025.08 - 2027.07*, Aalborg University, Aalborg, Denmark.
  - Postdoc
  - Spatio-Temporal Data Mining
  - Supervisors: [Prof. Christian S. Jensen](https://csj.cs.aau.dk/) and [Prof. Yan Zhao](https://yan20191113.github.io/)
- *2023.08 - 2024.05*, Microsoft Internet Engineering Institute, Microsoft, Suzhou, China.
  - Research Intern
  - Finance Technology
  - Mentor: [Nicholas Jing Yuan](https://scholar.google.com/citations?user=B-d1EHAAAAAJ&hl=zh-CN)
- *2019.09 - 2020.07*, Huawei Cloud Database Innovation Lab, Huawei Technologies Co. Ltd., Chengdu, China.
  - Research Intern
  - Time Series Analysis

# 🎖 Honors and Awards
- Best Paper Award at ICML@ML4Wireless (2025)
- The Outstanding Doctoral Dissertation of UESTC (2025)
- UESTC Academic Newcomer Award (2025)
- Best Student Paper Award Runner Up at DASFAA 2023
- Second-class People's Scholarship (2022, 2023, 2024)
- Best industry, systems and apps award at MDM 2022
- Second-class People's Scholarship (2020)
- First-class People's Scholarship (2019)
- First-class People's Scholarship (2015, 2016, 2017)

# ⏳ Professional Services

#### PC Member and Reviewer
- 2028: PVLDB
- 2027: ICDE, KDD, WWW, DASFAA
- 2026: KDD, SIGSPATIAL, ICDM, IJCAI, WSDM, CIKM, PAKDD
- 2025: KDD, IJCAI, CIKM, BigData
- 2024: KDD, IJCAI, CIKM
- 2023: IJCAI, CIKM, AAAI, BDMS@DASFAA

#### Journal Invited Reviewer
- IEEE Transactions on Knowledge and Data Engineering
- IEEE Transactions on Cybernetics
- Information Processing and Management
- Knowledge-based Systems
- Neural Networks
- Expert Systems with Applications
- Advanced Engineering Informatics
- Ocean Engineering
