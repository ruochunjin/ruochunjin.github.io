---
title: "Catching Inconsistencies in Vector Similarity Retrieval"
collection: publications
category: conferences
permalink: /publication/2027-catching-inconsistencies-vector-similarity-retrieval
excerpt: 'Zixiao Huang（协助指导博士生）, **Ruochun Jin***, Haotian Wang, Meng Zhang, Yuhua Tang. **SIGMOD 2027** (Round 2)，CCF推荐数据库A类会议，**通讯作者**。已集成至开源工具 [HuFu 虎符](https://github.com/ruochunjin/hufu)'
date: 2027-01-01
venue: 'SIGMOD 2027 (Round 2)'
paperurl: 'https://dl.acm.org/doi/10.1145/3856321'
citation: 'Zixiao Huang, Ruochun Jin*, Haotian Wang, Meng Zhang, Yuhua Tang. &quot;Catching Inconsistencies in Vector Similarity Retrieval.&quot; <i>SIGMOD 2027</i> (Round 2).'
---

**作者 Authors**: Zixiao Huang, **Ruochun Jin***, Haotian Wang, Meng Zhang, Yuhua Tang

**摘要 Abstract**: The rapid adoption of large language models and AI agents has driven the extensive use of vector databases for fundamental tasks such as retrieval-augmented generation, yet the issue of vector data consistency remains largely unaddressed despite significant optimizations in indexing and storage. Current systems rely on distance metrics that are insufficient to express complex logical dependencies, frequently resulting in vectors with high cosine similarity that correspond to semantically conflicting documents. Furthermore, detecting these inconsistencies using large language models incurs substantial computational overhead that conflicts with the stringent latency requirements of vector databases. To address this gap, we propose a fine-grained, efficient, and interpretable method for determining the consistency of vector data. Our approach utilizes a hypergraph representation of the retrieved documents to capture the semantics in natural language. Based on this representation, we formalize vector data consistency through hyper simulation, which extends graph simulation to recursively check the consistency of entities and relations. We further develop HyperMatch to compute the hyper simulation relation. Experimental results demonstrate that our method improves Answer F1 by 3.94% on average (up to 10.78%) in RAG tasks and F1 score by 0.94% on average (up to 2.80%) in conflict detection over the baselines. Additionally, it maintains an average execution time of 1.247 seconds per query, achieving speedups of up to 34.38× over LLM-based methods and 30.65× over graph simulation approaches.
