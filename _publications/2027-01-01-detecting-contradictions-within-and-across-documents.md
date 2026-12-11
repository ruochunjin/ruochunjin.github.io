---
title: "Detecting Contradictions Within and Across Documents"
collection: publications
category: conferences
permalink: /publication/2027-detecting-contradictions-within-and-across-documents
excerpt: 'Shenglin Chen（协助指导博士生）, Wenfei Fan, **Ruochun Jin***, Kexin Ma. **SIGMOD 2027** (Round 1)，CCF推荐数据库A类会议，姓氏字母排序，**通讯作者**。已集成至开源工具 [HuFu 虎符](https://github.com/ruochunjin/hufu)'
date: 2027-01-01
venue: 'SIGMOD 2027 (Round 1)'
paperurl: 'https://dl.acm.org/doi/10.1145/3837105'
citation: 'Shenglin Chen, Wenfei Fan, Ruochun Jin*, Kexin Ma. &quot;Detecting Contradictions Within and Across Documents.&quot; <i>SIGMOD 2027</i> (Round 1).'
---

**作者 Authors**: Shenglin Chen, Wenfei Fan, **Ruochun Jin***, Kexin Ma

**摘要 Abstract**: This paper presents DocChecker, a system for detecting textual contradictions. Given a document collection D, DocChecker identifies conflicting properties or relationships assigned to the same entity, both within and across documents. It adopts a graph-based paradigm: entities and their relations are extracted, represented as a property graph G, joined across documents, and enriched with domain knowledge. DocChecker introduces a class of rules that detect vertex- and edge-level contradictions in PTIME, unifying logical reasoning, ML predictions and NLP tools. We present how graphs are extracted, joined and enriched, and propose a parallel rule discovery algorithm with new generation, evaluation and validation strategies tailored for sparse contradictions. Using real-life documents, we empirically verify that DocChecker detects intra- and inter-document contradictions with an average F1-score of 0.900, up to 0.935, and it scales to large collections D in parallel.
