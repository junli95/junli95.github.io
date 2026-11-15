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
(# indicates equal contribution, and * indicates corresponding author)

<B>2026</B>

- Li Cai, <B>Jun Li</B>, Zhibing Sha, Zhigang Cai, Jianwei Liao. PhasedRR: Read Reclaim Scheduling without Page-level Access Counting. <i>IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD)</i>, 2026. <font color="#FF0000">(CCF-A)

- Jianwei Liao, Zhibing Sha, Yuanbo Li, <B>Jun Li</B>*, Zhigang Cai, Francois Trahay. Shuffler: A Novel Read Reclaim Scheme for Superblock Management in NAND Flash. <i>ACM Transactions on Storage (TOS)</i>, 2026. <font color="#FF0000">(CCF-A)

- Zhibing Sha#, <B>Jun Li</B>#, Jiaojiao Wu, Zhigang Cai, Yuanquan Shi, Jianwei Liao. Prefetching Mapping Table Entries to Speed up Address Translation in DRAM-less SSDs. <i>ACM Transactions on Storage (TOS)</i>, 2026. <font color="#FF0000">(CCF-A)

- <B>Jun Li</B>, Liang Chen, Wenzhang Wu, Mingzhe Hu. Toward Continuous Service in Enterprise-Level Distributed Block Storage Systems. <i>International Conference on Parallel Processing (ICPP ’26)</i>, 2026. (CCF-B)

<B>2025</B>

- Fan Yang, Jiaojiao Wu, Chenqi Xiao, <B>Jun Li</B>, Zhibing Sha, Zhigang Cai, Yuanquan Shi, Kanlun Tan, Jianwei Liao. Minimizing overhead of out-of-channel data exchanges to balance wear-outs and I/Os in RAID-enabled SSDs. <i>ACM Transactions on Architecture and Code Optimization (TACO)</i>, 2025. <font color="#FF0000">(CCF-A)

- Fan Yang, Toru Koizumi, <B>Jun Li</B>, Shu Sugita, Yuriko Yamauchi, Ryota Shioya, Junichiro Kadomoto, Hidetsugu Irie. Register Bridging: A Lightweight Microarchitectural Approach for Skipping Overhead Instructions in Distance‑Based ISA Processors. <i>IEEE International Conference on Computer Design (ICCD ’25)</i>, 2025. (CCF-B)

- Zhibing Sha, Shuaiwen Yu, Chengyong Tang, Zhigang Cai, Peng Tang, Min Huang, <B>Jun Li</B>, Jianwei Liao. Supports of Data Cache Division for Computational Solid-state Drives. <i>ACM Transactions on Architecture and Code Optimization (TACO)</i>, 2025. <font color="#FF0000">(CCF-A)

- Li Cai, Zhibing Sha, <B>Jun Li</B>, Jiaojiao Wu, Huanhuan Tian, Zhigang Cai, Jianwei Liao. Multi-level SLC Cache Architecture for SLC-TLC Hybrid Storage. <i>IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD)</i>, 2025. <font color="#FF0000">(CCF-A)

- <B>Jun Li</B>, Zhibing Sha, Fan Yang, Xiaofei Xu, Xiaobai Chen, Jieming Yin, Jianwei Liao. FineRR-ZNS: Enabling Fine-Granularity Read Refreshing for ZNS SSDs. <i>ACM/IEEE Design Automation Conference (DAC ’25)</i>, 2025. <font color="#FF0000">(CCF-A)

- Xiaobai Chen, Hao Dong, Jiacheng Mei, <B>Jun Li</B>, Yifei Tian, Jieming Yin, Fu Xiao. CAMC: a Multi-Chiplet Accelerator with Heterogeneous Memory-Based Computing Architecture for DNN Training. <i>IEEE International Symposium on Circuits and Systems (ISCAS ’25)</i>, 2025. (CCF-B)

- <B>Jun Li</B>, Xiaofei Xu, Zhibing Sha, Xiaobai Chen, Jieming Yin, Jianwei Liao. CoupledCB: Eliminating Wasted Pages in Copyback-based Garbage Collection for SSDs. <i>Design, Automation & Test in Europe Conference & Exhibition (DATE ’25)</i>, 2025. (CCF-B)

- Li Cai, Zhibing Sha, <B>Jun Li</B>, Jiaojiao Wu, Huanhuan Tian, Zhigang Cai, Jianwei Liao. A Two-level SLC Cache Hierarchy for Hybrid SSDs. <i>Design, Automation & Test in Europe Conference & Exhibition (DATE ’25)</i>, 2025. (CCF-B)

<B>2024</B>

- <B>Jun Li</B>, Zhigang Cai, Balazs Gerofi, Yutaka Ishikawa, Jianwei Liao. Page Type-aware Full-sequence Program Scheduling via Reinforcement Learning in High Density SSDs. <i>IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD)</i>, 2024. (ESWEEK-TCAD special issue) <font color="#FF0000">(CCF-A)

- Huanhuan Tian, Jiewen Tang, <B>Jun Li</B>, Zhibing Sha, Fan Yang, Zhigang Cai, Jianwei Liao. Modeling Retention Errors of 3D NAND Flash for Optimizing Data Placement. <i>ACM Transactions on Design Automation of Electronic Systems (TODAES)</i>, 2024. (CCF-B)

- Li Cai, <B>Jun Li</B>, Zhibing Sha, Zhigang Cai, Jianwei Liao. PhasedRR: Read Reclaim Scheduling without Page-level Access Counting. <i>International Conference on Massive Storage Systems and Technology (MSST ’24)</i>, 2024. (CCF-B)

- Fan Yang, Zhigang Cai, <B>Jun Li</B>, Balazs Gerofi, Francois Trahay, Zhibing Sha, Mingwang Zhao, Jianwei Liao. Adaptive Selection of Parity Chunk Update Methods in RAID-enabled SSDs. <i>International Conference on Massive Storage Systems and Technology (MSST ’24)</i>, 2024. (CCF-B)

- Jiaojiao Wu, Zhigang Cai, Fan Yang, <B>Jun Li</B>, Francois Trahay, Zheng Yang, Chao Wang, Jianwei Liao. Polling Sanitization to Balance I/O Latency and Data Security of High-density SSDs. <i>ACM Transactions on Storage (TOS)</i>, 2024. <font color="#FF0000">(CCF-A)

- Shuaiwen Yu, Zhibing Sha, Chengyong Tang, Zhigang Cai, Peng Tang, Min Huang, <B>Jun Li</B>, Jianwei Liao. Adaptive DRAM Cache Division for Computational Solid-state Drives. <i>Design, Automation & Test in Europe Conference & Exhibition (DATE ’24)</i>, 2024. (CCF-B)


<B>2023</B>

- Haodong Lin, Junhao Luo, <B>Jun Li</B>, Zhibing Sha, Zhigang Cai, Yuanquan Shi, Jianwei Liao. Fast Online Reconstruction for SSD-based RAID-5 Storage Systems. <i>IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD)</i>, 2023. <font color="#FF0000">(CCF-A)

- Zhibing Sha, Jiaojiao Wu, <B>Jun Li</B>, Balazs Gerofi, Zhigang Cai, Jianwei Liao. Proactive Stripe Reconstruction to Improve Cache Use Efficiency of SSD-Based RAID Systems. <i>ACM Transactions on Embedded Computing Systems (TECS)</i>, 2023. (CCF-B, ESWEEK-TECS special issue)

- Zhigang Cai, Chengyong Tang, Minjun Li, Francois Trahay, <B>Jun Li</B>, Zhibing Sha, Jiaojiao Wu, Fan Yang, Jianwei Liao. Re-aligning Across-page Requests for Flash-based Solid-state Drives. <i>International Conference on Parallel Processing (ICPP ’23)</i>, 2023.  (CCF-B)

- <B>Jun Li</B>, Balazs Gerofi, Francois Trahay, Zhigang Cai, Jianwei Liao. Rep-RAID: An Integrated Approach to Optimizing Data
Replication and Garbage Collection in RAID-enabled SSDs. <i>ACM SIGPLAN/SIGBED International Conference on Languages, Compilers, and Tools for Embedded Systems (LCTES '23)</i>, 2023.  (CCF-B)

- Zhibing Sha, <B>Jun Li</B>, Fengxiang Zhang, Min Huang, Zhigang Cai, Francois Trahay, Jianwei Liao. Visibility Graph-based Cache Management for DRAM Buffer Inside Solid-State Drives. <i>ACM Transactions on Storage (TOS)</i>, 2023. <font color="#FF0000">(CCF-A)

- Chengyong Tang, Zhibing Sha, <B>Jun Li</B>, Haodong Lin, Lei Chen, Jianwei Liao. Sequential Packaging-Based Cache Eviction for Ssd-Hdd Hybrid Storage. <i>Journal of Systems Architecture (JSA)</i>, 2023.  (CCF-B)

- Jianwei Liao, Jiewen Tang, <B>Jun Li</B>, Junhao Luo, Chenqi Xiao, Zhigang Cai, Lei Chen. Modeling Retention Errors on Modern 3D-Flash Products. <i>IEEE International Symposium on Circuits and Systems (ISCAS ’23)</i>, 2023.  (CCF-B)

- Fan Yang, Chenqi Xiao, <B>Jun Li</B>, Zhibing Sha, Zhigang Cai, Jianwei Liao. Out-of-channel data placement for balancing wear-out and I/O workloads in RAID-enabled SSDs. <i>Design, Automation & Test in Europe Conference & Exhibition (DATE ’23)</i>, 2023.  (CCF-B)

<B>2022</B>

- Haodong Lin, <B>Jun Li</B>, Zhibing Sha, Zhigang Cai, Balazs Gerofi, Yuanquan Shi, Jianwei Liao. Adaptive Management with Request Granularity for DRAM Cache inside NAND-based SSDs. <i>IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD)</i>, 2022. <font color="#FF0000">(CCF-A)

- Jianwei Liao<sup>§</sup>, <B>Jun Li</B>, Mingwang Zhao, Zhibing Sha, Zhigang Cai. Read Refresh Scheduling and Data Reallocation against Read Disturb in SSDs. <i>ACM Transactions on Embedded Computing Systems (TECS)</i>, 2022. (CCF-B, <sup>§</sup>Ph.D advisor)

- Guodong Peng, <B>Jun Li</B>, Mingwang Zhao, Minjun Li, Zhibing Sha, Min Huang, Zhigang Cai. Delaying Large Write Requests to Trade off I/O Performance and Long-Tail Latency in SSDs. <i>IEEE International Conference on High Performance Computing and Communications (HPCC ’22)</i>, 2022.

- Jiaojiao Wu, <B>Jun Li</B>, Zhibing Sha, Zhigang Cai, Jianwei Liao. Adaptive Switch on Wear Leveling for Enhancing I/O Latency and Lifetime of High-density SSDs. <i>IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD)</i>, 2022. (ESWEEK-TCAD special issue) <font color="#FF0000">(CCF-A)

- <B>Jun Li</B>, Xiaofei Xu, Zhigang Cai, Jianwei Liao, Kenli Li, Balazs Gerofi, Yutaka Ishikawa. Pattern-based Prefetching with Adaptive Cache Management Inside of Solid-State Drives. <i>ACM Transactions on Storage (TOS)</i>, 2022. <font color="#FF0000">(CCF-A)

- Haodong Lin, Zhibing Sha, <B>Jun Li</B>, Zhigang Cai, Balazs Gerofi, Yuanquan Shi, Jianwei Liao. DRAM Cache Management with Request Granularity for NAND-based SSDs. <i>International Conference on Parallel Processing (ICPP ’22)</i>, 2022. (CCF-B)

- Zhibing Sha, <B>Jun Li</B>, Zhigang Cai, Min Huang, Jianwei Liao, Francois Trahay. Degraded Mode benefited I/O Scheduling to Ensure I/O Responsiveness in RAID-enabled SSDs. <i>ACM Transactions on Design Automation of Electronic Systems (TODAES)</i>, 2022. (CCF-B)

<B>2021</B>

- <B>Jun Li</B>, Minjun Li, Zhigang Cai, Francois Trahay, Mohamed Wahib, Balazs Gerofi, Zhiming Liu, Min Huang, Jianwei Liao. Intra-page Cache Update in SLC-mode with Partial Programming in High Density SSDs. <i>International Conference on Parallel Processing (ICPP ’21)</i>, 2021. (CCF-B)

- Haodong Lin, <B>Jun Li</B>, Zhibing Sha, Zhigang Cai, Jianwei Liao, Yuanquan Shi. A Novel CFLRU-Based Cache Management Approach for NAND-Based SSDs. <i> IFIP International Conference on Network and Parallel Computing (NPC ’21)</i>, 2021.

- Zhibing Sha, <B>Jun Li</B>, Lihao Song, Jiewen Tang, Ming Huang, Zhigang Cai, Lianju Qian, Jianwei Liao, Zhiming Liu. Low I/O Intensity-aware Partial GC Scheduling to Reduce Long-tail Latency in SSDs. <i>ACM Transactions on Architecture and Code Optimization (TACO)</i>, 2021. <font color="#FF0000">(CCF-A)

- Mingwang Zhao, <B>Jun Li</B>, Zhigang Cai, Jianwei Liao, Yuanquan Shi. Block Attribute-aware Data Reallocation to Alleviate Read Disturb in SSDs. <i>Design, Automation & Test in Europe Conference & Exhibition (DATE ’21)</i>, 2021. (CCF-B)

<B>2020</B>

- <B>Jun Li</B>, Bowen Huang, Zhibing Sha, Zhigang Cai, Jianwei Liao, Balazs Gerofi, Yutaka Ishikawa. Mitigating Negative Impacts of Read Disturb in SSDs. <i>ACM Transactions on Design Automation of Electronic Systems (TODAES)</i>, 2020. (CCF-B)

- <B>Jun Li</B>#, Zhibing Sha#, Zhigang Cai, Francois Trahay, and Jianwei Liao. Patch-based Data Management for Dual-copy Buffers in RAID-enabled SSDs. <i>IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD)</i>, 2020. (ESWEEK-TCAD special issue) <font color="#FF0000">(CCF-A) CASES 2020 Best Paper Candidate

<B>2019</B>

- <B>Jun Li</B>, Xiaofei Xu, Xiaoning Peng, Jianwei Liao. Pattern-based Write Scheduling and Read Balance-oriented Wear-leveling for Solid State Drivers. <i>International Conference on Massive Storage Systems and Technology (MSST ’19)</i>, 2019. (CCF-B)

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

- Journel Reviewer: TACO, TOS, TC, TPDS, TCAD, TKDE, TDSC, TMC, TVLSI, TCSVT, TCC, TR, TED, TCE, TDMR, TETC, CAL, Micro, IoT-J, JETCAS, JCST, JSA, SUSCOM, Advanced Science, Advanced Electronic Materials, ...

# Clustrmaps
<a href="https://mapmyvisitors.com/web/1c9ht"  title="Visit tracker"><img src="https://mapmyvisitors.com/map.png?d=NbSve3qErJTa0awqN7c6z-8rfs54Tw8OxCAiHfI_Krk&cl=ffffff" /></a>

