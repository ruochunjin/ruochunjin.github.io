---
title: "VOMEL: Void-Aware Optimization for Multimodal Entity Linking"
collection: publications
category: conferences
permalink: /publication/2026-vomel-void-aware-optimization-multimodal-entity-linking
excerpt: 'Jintao Huang（协助指导博士生）, **Ruochun Jin**, Bojun Li, Yuanxi Peng. **ACM MM 2026**，CCF推荐计算机图形学与多媒体A类会议'
date: 2026-10-01
venue: 'ACM MM 2026'
paperurl: 'https://dl.acm.org/doi/10.1145/3767308.3835456'
citation: 'Jintao Huang, Ruochun Jin, Bojun Li, Yuanxi Peng. &quot;VOMEL: Void-Aware Optimization for Multimodal Entity Linking.&quot; <i>ACM MM 2026</i>.'
---

**作者 Authors**: Jintao Huang, **Ruochun Jin**, Bojun Li, Yuanxi Peng

**摘要 Abstract**: Multimodal Entity Linking (MEL) aims to link ambiguous multimodal mentions to their corresponding entities within a multimodal knowledge base (MMKB). Existing methods focus on designing fine-grained multimodal interaction and fusion mechanisms, and have achieved promising results. However, the void problem in mentions and entities, i.e. the missing textual or visual information, still hinders their performance in real-life datasets. In order to address this issue, we first categorize the void problem as void description, void image, and void entity, and then tackle them via description generation, void image learning, and void entity penalty, respectively. We also propose two optimization techniques, namely hard negative sampling and MLLM reranking, to further enhance the performance of MEL task. Extensive experiments on three public MEL datasets demonstrate that our method consistently outperforms existing approaches. Specifically, our base model without reranking improves H@1 by up to 3.66%, while the complete version extends this improvement to 8.86% over the strongest baseline. Moreover, our base method achieves up to a 6.99% H@1 increase in low-resource settings.
