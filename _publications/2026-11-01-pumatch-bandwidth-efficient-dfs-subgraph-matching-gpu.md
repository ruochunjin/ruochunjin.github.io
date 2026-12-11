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

**摘要 Abstract**: Subgraph matching is a fundamental primitive in graph analytics, and GPUs are widely used to accelerate it. However, as real-world graphs keep growing, they increasingly exceed GPU memory capacity, forcing memory oversubscription in which host-device data transfer bandwidth becomes the dominant bottleneck. Existing GPU subgraph matching methods assume that the graph resides in GPU memory, and degrade severely under oversubscription. This paper presents PUMatch, a bandwidth-efficient DFS-based subgraph matching system designed for GPU memory oversubscription. By adopting a depth-first-search-based exploration strategy with a compact working set, PUMatch reduces host-device data movement and sustains high matching throughput even when the graph far exceeds GPU memory capacity.
