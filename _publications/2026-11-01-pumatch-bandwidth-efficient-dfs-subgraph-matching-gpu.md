---
title: "PUMatch: Bandwidth-Efficient DFS-based Subgraph Matching under GPU Memory Oversubscription"
collection: publications
category: conferences
permalink: /publication/2026-pumatch-bandwidth-efficient-dfs-subgraph-matching-gpu
excerpt: 'Chen Chen, Junsheng Chang, Xin Yang, **Ruochun Jin**, Li Shen, Kai Lu. **SC 2026**，CCF推荐体系结构A类会议。开源实现：[PUMatch](https://github.com/DoubleChen-cc/PUMatch)'
date: 2026-11-01
venue: 'SC 2026'
paperurl: 'https://www.computer.org/csdl/proceedings-article/sc/2026/478900c360/2lkuB8Crmww'
citation: 'Chen Chen, Junsheng Chang, Xin Yang, Ruochun Jin, Li Shen, Kai Lu. &quot;PUMatch: Bandwidth-Efficient DFS-based Subgraph Matching under GPU Memory Oversubscription.&quot; <i>SC 2026</i>.'
---

**作者 Authors**: Chen Chen, Junsheng Chang, Xin Yang, **Ruochun Jin**, Li Shen, Kai Lu

**摘要 Abstract**: Subgraph matching is a fundamental graph analysis operation. However, growing graph sizes lead to GPU memory oversubscription, where frequent CPU-GPU data transfers become the primary performance bottleneck. Existing Unified Memory (UM) solutions suffer from severe bandwidth waste due to coarse-grained page transfers of irrelevant data. Furthermore, the BFS-based approaches often fail due to intermediate result explosion. To address these challenges, we present PUMatch, a bandwidth-efficient, DFS-based CPU-GPU collaborative framework designed specifically for memory oversubscription scenarios. PUMatch introduces four key innovations: (1) Dual-scale packaging: We reorganize missing vertex neighborhoods into compact CSR packages on the CPU, utilizing dual-scale sizes (2KB for on-demand access, 16KB for prefetching) to improve bandwidth efficiency. (2) Synchronization-free asynchronous coordination: We design a CPU-GPU coordination protocol tailored specifically for DFS-based execution. (3) Orthogonal scheduling and trie-based resumption: We introduce a warp scheduling strategy and resumption method based on a shared Branch Cache Trie that operates orthogonally to the SM's built-in warp scheduler. (4) Adaptive hybrid data access scheme: We propose a hybrid strategy combining compact neighbor packaging with UM, dynamically optimizing the decision threshold via a lightweight learning-based controller to maximize bandwidth efficiency. Extensive experiments on real-world graphs with billions of edges show that, under the same GPU memory cap, PUMatch completes all evaluated workloads whereas the BFS-based baseline GAMMA runs out of memory on four of the five graphs. On Friendster, where GAMMA completes, PUMatch achieves up to 10.49× speedup over GAMMA and up to 3.45× over the DFS-based baseline STMatch(UM). Across all five graphs, PUMatch achieves average speedups of 1.13×-2.20× over STMatch(UM), while reducing PCIe data transfer volume by up to 73%. On Friendster, PUMatch achieves up to 7.9× speedup over distributed GAMMA in the evaluated MPI cluster environment.
