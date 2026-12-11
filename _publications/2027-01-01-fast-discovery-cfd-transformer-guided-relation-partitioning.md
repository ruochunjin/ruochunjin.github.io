---
title: "Fast Discovery of Conditional Functional Dependencies via Transformer-Guided Relation Partitioning"
collection: publications
category: conferences
permalink: /publication/2027-fast-discovery-cfd-transformer-guided-relation-partitioning
excerpt: '**Ruochun Jin**, Shenglin Chen（协助指导博士生）, Xi Wang, Siyi Yang, Ting Wang. **VLDB 2027**，CCF推荐数据库A类会议，**第一作者**。已集成至开源工具 [NeSyDep](https://github.com/ruochunjin/NeSyDep)'
date: 2027-01-01
venue: 'Proceedings of the VLDB Endowment (VLDB 2027)'
paperurl: 'https://dlnext.acm.org/doi/pdf/10.14778/3849423.3849448'
citation: 'Ruochun Jin, Shenglin Chen, Xi Wang, Siyi Yang, Ting Wang. &quot;Fast Discovery of Conditional Functional Dependencies via Transformer-Guided Relation Partitioning.&quot; <i>Proc. VLDB Endow.</i> (VLDB 2027).'
---

**作者 Authors**: **Ruochun Jin**, Shenglin Chen, Xi Wang, Siyi Yang, Ting Wang

**摘要 Abstract**: Discovering conditional functional dependencies (CFDs) in large relations has been a long-standing challenge due to prohibitive computational costs. We propose SCFDM, a Transformer-guided framework that accelerates the discovery by modeling CFDs as latent conditional distributions. By projecting relational data into a high-dimensional space via a Transformer-based model, SCFDM leverages self-attention saliency to identify correlated attributes by capturing their interaction strengths. This neural-driven insight allows SCFDM to divide the exponentially large search space into independent smaller ones. To ensure discovery quality, we propose a diversity-aware sampling strategy with a theoretical lower bound for discovery accuracy, which reduces input size with performance guarantee of CFD discovery. This Transformer-guided division of the input relation enables data parallelism for any existing CFD discovery algorithm. Extensive experiments on seven real-world and synthetic datasets demonstrate that SCFDM achieves an average speedup of 105.18× (up to 136.49×) compared with baselines while maintaining high discovery accuracy of over 90%.
