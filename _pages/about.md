---
permalink: /
title: "xxx"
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

Jun Li is currently a Lecturer in <a href="https://jiemingyin.github.io/"  target="view_frame">Prof. Jieming Yin</a>'s Group in <a href="https://cs.njupt.edu.cn/"  target="view_frame">School of Computer Science</a> at <a href="https://www.njupt.edu.cn/"  target="view_frame">Nanjing University of Posts and Telecommunications</a>. He received the Ph.D. degree from <a href="https://www.swu.edu.cn/"  target="view_frame">Southwest University</a> in 2024 (supervised by <a href="http://cis.swu.edu.cn/info/1013/1168.htm"  target="view_frame">Prof. Jianwei Liao</a>). He was a one-year Visiting Ph.D. Student at <a href="https://www.nii.ac.jp/en/"  target="view_frame">National Institute of Informatics</a> (supervised by <a href="https://scholar.google.com/citations?user=MGXYDSsAAAAJ&hl=ja/"  target="view_frame">Prof. Yutaka Ishikawa</a>) from 2022 to 2023. His research interest is in the area of flash memory and computer architecture optimization, and his research outcomes have been published in premier journals and conferences including TOS, TACO, TCAD, TECS, TODAES, DAC, DATE, MSST, ICPP, ICCD, LCTES, ISCAS. His work has been recognized with CASES 2020 Best Paper Candidate.

Click [here](CV.pdf) to see the up-to-date version of my CV. (Last updated: Jan. 2026)

# 🔥 News

- *2026.03*: One paper is accepted by IEEE TCAD.
- *2026.01*: One paper is accepted by ACM TOS.
- *2025.12*: One paper is accepted by ACM TOS.
- *2025.11*: One paper is accepted by ACM TACO.
- *2025.08*: One paper is accepted by ICCD 2025.
- *2025.06*: One paper is accepted by ACM TACO.
- *2025.06*: One paper is accepted by IEEE TCAD.
- *2025.02*: One paper is accepted by DAC 2025.
- *2025.01*: One paper is accepted by ISCAS 2025.

[More...](news)

# 📝 Publications

<sup>#</sup> Equal contribution, <sup>*</sup> Corresponding author

### 2026

- **PhasedRR: Read Reclaim Scheduling without Page-level Access Counting**<br>
  <span class="pub-authors">Li Cai, <strong>Jun Li</strong>, Zhibing Sha, Zhigang Cai, Jianwei Liao</span><br>
  *IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD)*, 2026. <span class="pub-ccf-a">(CCF-A)</span>

- **Shuffler: A Novel Read Reclaim Scheme for Superblock Management in NAND Flash**<br>
  <span class="pub-authors">Jianwei Liao, Zhibing Sha, Yuanbo Li, <strong>Jun Li<sup>&#42;</sup></strong>, Zhigang Cai, Francois Trahay</span><br>
  *ACM Transactions on Storage (TOS)*, 2026. <span class="pub-ccf-a">(CCF-A)</span>

- **Prefetching Mapping Table Entries to Speed up Address Translation in DRAM-less SSDs**<br>
  <span class="pub-authors">Zhibing Sha<sup>&#35;</sup>, <strong>Jun Li<sup>&#35;</sup></strong>, Jiaojiao Wu, Zhigang Cai, Yuanquan Shi, Jianwei Liao</span><br>
  *ACM Transactions on Storage (TOS)*, 2026. <span class="pub-ccf-a">(CCF-A)</span>

- **Toward Continuous Service in Enterprise-Level Distributed Block Storage Systems**<br>
  <span class="pub-authors"><strong>Jun Li</strong>, Liang Chen, Wenzhang Wu, Mingzhe Hu</span><br>
  *International Conference on Parallel Processing (ICPP ’26)*, 2026. (CCF-B)

### 2025

- **Minimizing overhead of out-of-channel data exchanges to balance wear-outs and I/Os in RAID-enabled SSDs**<br>
  <span class="pub-authors">Fan Yang, Jiaojiao Wu, Chenqi Xiao, <strong>Jun Li</strong>, Zhibing Sha, Zhigang Cai, Yuanquan Shi, Kanlun Tan, Jianwei Liao</span><br>
  *ACM Transactions on Architecture and Code Optimization (TACO)*, 2025. <span class="pub-ccf-a">(CCF-A)</span>

- **Register Bridging: A Lightweight Microarchitectural Approach for Skipping Overhead Instructions in Distance-Based ISA Processors**<br>
  <span class="pub-authors">Fan Yang, Toru Koizumi, <strong>Jun Li</strong>, Shu Sugita, Yuriko Yamauchi, Ryota Shioya, Junichiro Kadomoto, Hidetsugu Irie</span><br>
  *IEEE International Conference on Computer Design (ICCD ’25)*, 2025. (CCF-B)

- **Supports of Data Cache Division for Computational Solid-state Drives**<br>
  <span class="pub-authors">Zhibing Sha, Shuaiwen Yu, Chengyong Tang, Zhigang Cai, Peng Tang, Min Huang, <strong>Jun Li</strong>, Jianwei Liao</span><br>
  *ACM Transactions on Architecture and Code Optimization (TACO)*, 2025. <span class="pub-ccf-a">(CCF-A)</span>

- **Multi-level SLC Cache Architecture for SLC-TLC Hybrid Storage**<br>
  <span class="pub-authors">Li Cai, Zhibing Sha, <strong>Jun Li</strong>, Jiaojiao Wu, Huanhuan Tian, Zhigang Cai, Jianwei Liao</span><br>
  *IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD)*, 2025. <span class="pub-ccf-a">(CCF-A)</span>

- **FineRR-ZNS: Enabling Fine-Granularity Read Refreshing for ZNS SSDs**<br>
  <span class="pub-authors"><strong>Jun Li</strong>, Zhibing Sha, Fan Yang, Xiaofei Xu, Xiaobai Chen, Jieming Yin, Jianwei Liao</span><br>
  *ACM/IEEE Design Automation Conference (DAC ’25)*, 2025. <span class="pub-ccf-a">(CCF-A)</span>

- **CAMC: a Multi-Chiplet Accelerator with Heterogeneous Memory-Based Computing Architecture for DNN Training**<br>
  <span class="pub-authors">Xiaobai Chen, Hao Dong, Jiacheng Mei, <strong>Jun Li</strong>, Yifei Tian, Jieming Yin, Fu Xiao</span><br>
  *IEEE International Symposium on Circuits and Systems (ISCAS ’25)*, 2025. (CCF-B)

- **CoupledCB: Eliminating Wasted Pages in Copyback-based Garbage Collection for SSDs**<br>
  <span class="pub-authors"><strong>Jun Li</strong>, Xiaofei Xu, Zhibing Sha, Xiaobai Chen, Jieming Yin, Jianwei Liao</span><br>
  *Design, Automation & Test in Europe Conference & Exhibition (DATE ’25)*, 2025. (CCF-B)

- **A Two-level SLC Cache Hierarchy for Hybrid SSDs**<br>
  <span class="pub-authors">Li Cai, Zhibing Sha, <strong>Jun Li</strong>, Jiaojiao Wu, Huanhuan Tian, Zhigang Cai, Jianwei Liao</span><br>
  *Design, Automation & Test in Europe Conference & Exhibition (DATE ’25)*, 2025. (CCF-B)

### 2024

- **Page Type-aware Full-sequence Program Scheduling via Reinforcement Learning in High Density SSDs**<br>
  <span class="pub-authors"><strong>Jun Li</strong>, Zhigang Cai, Balazs Gerofi, Yutaka Ishikawa, Jianwei Liao</span><br>
  *IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD)*, 2024. (ESWEEK-TCAD special issue) <span class="pub-ccf-a">(CCF-A)</span>

- **Modeling Retention Errors of 3D NAND Flash for Optimizing Data Placement**<br>
  <span class="pub-authors">Huanhuan Tian, Jiewen Tang, <strong>Jun Li</strong>, Zhibing Sha, Fan Yang, Zhigang Cai, Jianwei Liao</span><br>
  *ACM Transactions on Design Automation of Electronic Systems (TODAES)*, 2024. (CCF-B)

- **PhasedRR: Read Reclaim Scheduling without Page-level Access Counting**<br>
  <span class="pub-authors">Li Cai, <strong>Jun Li</strong>, Zhibing Sha, Zhigang Cai, Jianwei Liao</span><br>
  *International Conference on Massive Storage Systems and Technology (MSST ’24)*, 2024. (CCF-B)

- **Adaptive Selection of Parity Chunk Update Methods in RAID-enabled SSDs**<br>
  <span class="pub-authors">Fan Yang, Zhigang Cai, <strong>Jun Li</strong>, Balazs Gerofi, Francois Trahay, Zhibing Sha, Mingwang Zhao, Jianwei Liao</span><br>
  *International Conference on Massive Storage Systems and Technology (MSST ’24)*, 2024. (CCF-B)

- **Polling Sanitization to Balance I/O Latency and Data Security of High-density SSDs**<br>
  <span class="pub-authors">Jiaojiao Wu, Zhigang Cai, Fan Yang, <strong>Jun Li</strong>, Francois Trahay, Zheng Yang, Chao Wang, Jianwei Liao</span><br>
  *ACM Transactions on Storage (TOS)*, 2024. <span class="pub-ccf-a">(CCF-A)</span>

- **Adaptive DRAM Cache Division for Computational Solid-state Drives**<br>
  <span class="pub-authors">Shuaiwen Yu, Zhibing Sha, Chengyong Tang, Zhigang Cai, Peng Tang, Min Huang, <strong>Jun Li</strong>, Jianwei Liao</span><br>
  *Design, Automation & Test in Europe Conference & Exhibition (DATE ’24)*, 2024. (CCF-B)

### 2023

- **Fast Online Reconstruction for SSD-based RAID-5 Storage Systems**<br>
  <span class="pub-authors">Haodong Lin, Junhao Luo, <strong>Jun Li</strong>, Zhibing Sha, Zhigang Cai, Yuanquan Shi, Jianwei Liao</span><br>
  *IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD)*, 2023. <span class="pub-ccf-a">(CCF-A)</span>

- **Proactive Stripe Reconstruction to Improve Cache Use Efficiency of SSD-Based RAID Systems**<br>
  <span class="pub-authors">Zhibing Sha, Jiaojiao Wu, <strong>Jun Li</strong>, Balazs Gerofi, Zhigang Cai, Jianwei Liao</span><br>
  *ACM Transactions on Embedded Computing Systems (TECS)*, 2023. (CCF-B, ESWEEK-TECS special issue)

- **Re-aligning Across-page Requests for Flash-based Solid-state Drives**<br>
  <span class="pub-authors">Zhigang Cai, Chengyong Tang, Minjun Li, Francois Trahay, <strong>Jun Li</strong>, Zhibing Sha, Jiaojiao Wu, Fan Yang, Jianwei Liao</span><br>
  *International Conference on Parallel Processing (ICPP ’23)*, 2023. (CCF-B)

- **Rep-RAID: An Integrated Approach to Optimizing Data Replication and Garbage Collection in RAID-enabled SSDs**<br>
  <span class="pub-authors"><strong>Jun Li</strong>, Balazs Gerofi, Francois Trahay, Zhigang Cai, Jianwei Liao</span><br>
  *ACM SIGPLAN/SIGBED International Conference on Languages, Compilers, and Tools for Embedded Systems (LCTES ’23)*, 2023. (CCF-B)

- **Visibility Graph-based Cache Management for DRAM Buffer Inside Solid-State Drives**<br>
  <span class="pub-authors">Zhibing Sha, <strong>Jun Li</strong>, Fengxiang Zhang, Min Huang, Zhigang Cai, Francois Trahay, Jianwei Liao</span><br>
  *ACM Transactions on Storage (TOS)*, 2023. <span class="pub-ccf-a">(CCF-A)</span>

- **Sequential Packaging-Based Cache Eviction for Ssd-Hdd Hybrid Storage**<br>
  <span class="pub-authors">Chengyong Tang, Zhibing Sha, <strong>Jun Li</strong>, Haodong Lin, Lei Chen, Jianwei Liao</span><br>
  *Journal of Systems Architecture (JSA)*, 2023. (CCF-B)

- **Modeling Retention Errors on Modern 3D-Flash Products**<br>
  <span class="pub-authors">Jianwei Liao, Jiewen Tang, <strong>Jun Li</strong>, Junhao Luo, Chenqi Xiao, Zhigang Cai, Lei Chen</span><br>
  *IEEE International Symposium on Circuits and Systems (ISCAS ’23)*, 2023. (CCF-B)

- **Out-of-channel data placement for balancing wear-out and I/O workloads in RAID-enabled SSDs**<br>
  <span class="pub-authors">Fan Yang, Chenqi Xiao, <strong>Jun Li</strong>, Zhibing Sha, Zhigang Cai, Jianwei Liao</span><br>
  *Design, Automation & Test in Europe Conference & Exhibition (DATE ’23)*, 2023. (CCF-B)

### 2022

- **Adaptive Management with Request Granularity for DRAM Cache inside NAND-based SSDs**<br>
  <span class="pub-authors">Haodong Lin, <strong>Jun Li</strong>, Zhibing Sha, Zhigang Cai, Balazs Gerofi, Yuanquan Shi, Jianwei Liao</span><br>
  *IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD)*, 2022. <span class="pub-ccf-a">(CCF-A)</span>

- **Read Refresh Scheduling and Data Reallocation against Read Disturb in SSDs**<br>
  <span class="pub-authors">Jianwei Liao<sup>§</sup>, <strong>Jun Li</strong>, Mingwang Zhao, Zhibing Sha, Zhigang Cai</span><br>
  *ACM Transactions on Embedded Computing Systems (TECS)*, 2022. (CCF-B, <sup>§</sup>Ph.D. advisor)

- **Delaying Large Write Requests to Trade off I/O Performance and Long-Tail Latency in SSDs**<br>
  <span class="pub-authors">Guodong Peng, <strong>Jun Li</strong>, Mingwang Zhao, Minjun Li, Zhibing Sha, Min Huang, Zhigang Cai</span><br>
  *IEEE International Conference on High Performance Computing and Communications (HPCC ’22)*, 2022.

- **Adaptive Switch on Wear Leveling for Enhancing I/O Latency and Lifetime of High-density SSDs**<br>
  <span class="pub-authors">Jiaojiao Wu, <strong>Jun Li</strong>, Zhibing Sha, Zhigang Cai, Jianwei Liao</span><br>
  *IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD)*, 2022. (ESWEEK-TCAD special issue) <span class="pub-ccf-a">(CCF-A)</span>

- **Pattern-based Prefetching with Adaptive Cache Management Inside of Solid-State Drives**<br>
  <span class="pub-authors"><strong>Jun Li</strong>, Xiaofei Xu, Zhigang Cai, Jianwei Liao, Kenli Li, Balazs Gerofi, Yutaka Ishikawa</span><br>
  *ACM Transactions on Storage (TOS)*, 2022. <span class="pub-ccf-a">(CCF-A)</span>

- **DRAM Cache Management with Request Granularity for NAND-based SSDs**<br>
  <span class="pub-authors">Haodong Lin, Zhibing Sha, <strong>Jun Li</strong>, Zhigang Cai, Balazs Gerofi, Yuanquan Shi, Jianwei Liao</span><br>
  *International Conference on Parallel Processing (ICPP ’22)*, 2022. (CCF-B)

- **Degraded Mode benefited I/O Scheduling to Ensure I/O Responsiveness in RAID-enabled SSDs**<br>
  <span class="pub-authors">Zhibing Sha, <strong>Jun Li</strong>, Zhigang Cai, Min Huang, Jianwei Liao, Francois Trahay</span><br>
  *ACM Transactions on Design Automation of Electronic Systems (TODAES)*, 2022. (CCF-B)

### 2021

- **Intra-page Cache Update in SLC-mode with Partial Programming in High Density SSDs**<br>
  <span class="pub-authors"><strong>Jun Li</strong>, Minjun Li, Zhigang Cai, Francois Trahay, Mohamed Wahib, Balazs Gerofi, Zhiming Liu, Min Huang, Jianwei Liao</span><br>
  *International Conference on Parallel Processing (ICPP ’21)*, 2021. (CCF-B)

- **A Novel CFLRU-Based Cache Management Approach for NAND-Based SSDs**<br>
  <span class="pub-authors">Haodong Lin, <strong>Jun Li</strong>, Zhibing Sha, Zhigang Cai, Jianwei Liao, Yuanquan Shi</span><br>
  *IFIP International Conference on Network and Parallel Computing (NPC ’21)*, 2021.

- **Low I/O Intensity-aware Partial GC Scheduling to Reduce Long-tail Latency in SSDs**<br>
  <span class="pub-authors">Zhibing Sha, <strong>Jun Li</strong>, Lihao Song, Jiewen Tang, Ming Huang, Zhigang Cai, Lianju Qian, Jianwei Liao, Zhiming Liu</span><br>
  *ACM Transactions on Architecture and Code Optimization (TACO)*, 2021. <span class="pub-ccf-a">(CCF-A)</span>

- **Block Attribute-aware Data Reallocation to Alleviate Read Disturb in SSDs**<br>
  <span class="pub-authors">Mingwang Zhao, <strong>Jun Li</strong>, Zhigang Cai, Jianwei Liao, Yuanquan Shi</span><br>
  *Design, Automation & Test in Europe Conference & Exhibition (DATE ’21)*, 2021. (CCF-B)

### 2020

- **Mitigating Negative Impacts of Read Disturb in SSDs**<br>
  <span class="pub-authors"><strong>Jun Li</strong>, Bowen Huang, Zhibing Sha, Zhigang Cai, Jianwei Liao, Balazs Gerofi, Yutaka Ishikawa</span><br>
  *ACM Transactions on Design Automation of Electronic Systems (TODAES)*, 2020. (CCF-B)

- **Patch-based Data Management for Dual-copy Buffers in RAID-enabled SSDs**<br>
  <span class="pub-authors"><strong>Jun Li<sup>&#35;</sup></strong>, Zhibing Sha<sup>&#35;</sup>, Zhigang Cai, Francois Trahay, and Jianwei Liao</span><br>
  *IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD)*, 2020. (ESWEEK-TCAD special issue) <span class="pub-ccf-a">(CCF-A)</span><br>
  <span class="pub-award"><strong><em>CASES 2020 Best Paper Candidate</em></strong></span>

### 2019

- **Pattern-based Write Scheduling and Read Balance-oriented Wear-leveling for Solid State Drivers**<br>
  <span class="pub-authors"><strong>Jun Li</strong>, Xiaofei Xu, Xiaoning Peng, Jianwei Liao</span><br>
  *International Conference on Massive Storage Systems and Technology (MSST ’19)*, 2019. (CCF-B)


# 🎖 Honors and Awards

- Outstanding Graduate Student of Chongqing, 2024

- Gold Award of Chongqing, China International College Students’ Innovation Competition, 2023 (Team leader)

- National Scholarship for PhD Student, 2022

- Merit Student of Chongqing, 2022

- Outstanding Master Dissertation of Chongqing, 2021

- DAC Young Fellow, 2021

- Pacemaker to Outstanding Graduate Student of Southwest University, 2021 (Top 10 per year)

- National Scholarship for PhD Student, 2021

- PISEN Scholarship, 2021

- Best Paper Candidate, ACM/IEEE International Conference on Compilers, Architecture, and Synthesis for Embedded Systems (CASES, part of ESWEEK), 2020 (Top 2.75%=3/109)

- National Scholarship for Master Student, 2019

<span class='anchor' id='-teaching'></span>
# 👨‍🏫 Teaching

- Operating System Design and Implementation, Nanjing University of Posts and Telecommunications, 2026 Spring.

- Compiler Principles, Nanjing University of Posts and Telecommunications, 2026 Spring.

<span class='anchor' id='-Activities'></span>
# 💬 Activities

- Executive Committee Member of CCF Technical Committee on Computer Architecture (CCF体系结构专委会执行委员), 2026-

- Conference Service: Artifact Evaluation Committee of USENIX FAST 2027, Artifact Evaluation Committee of USENIX FAST 2026, Reviewer of APPT 2025, ...

- Journel Reviewer: ACM CSUR, TACO, TOS, TC, TPDS, TCAD, TKDE, TDSC, TMC, TVLSI, TCSVT, TCC, TR, TED, TCE, TDMR, TETC, CAL, Micro, IoT-J, JETCAS, JCST, JSA, SUSCOM, Advanced Science, Advanced Electronic Materials, ...

# Clustrmaps
<a href="https://mapmyvisitors.com/web/1c9ht"  title="Visit tracker"><img src="https://mapmyvisitors.com/map.png?d=NbSve3qErJTa0awqN7c6z-8rfs54Tw8OxCAiHfI_Krk&cl=ffffff" /></a>

