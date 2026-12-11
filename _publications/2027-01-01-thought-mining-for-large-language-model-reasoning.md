---
title: "Thought Mining for Large Language Model Reasoning"
collection: publications
category: conferences
permalink: /publication/2027-thought-mining-for-large-language-model-reasoning
excerpt: 'Xi Wang（协助指导博士生）, Zixiao Huang, Tailai Zhang, Yuhua Tang, **Ruochun Jin***. **VLDB 2027**，CCF推荐数据库A类会议，**通讯作者**。已集成至开源工具 [DaYan 大衍](https://github.com/ruochunjin/dayan)'
date: 2027-01-01
venue: 'Proceedings of the VLDB Endowment (VLDB 2027)'
paperurl: 'https://www.vldb.org/pvldb/vol19/p5272-jin.pdf'
citation: 'Xi Wang, Zixiao Huang, Tailai Zhang, Yuhua Tang, Ruochun Jin*. &quot;Thought Mining for Large Language Model Reasoning.&quot; <i>Proc. VLDB Endow.</i> (VLDB 2027).'
---

**作者 Authors**: Xi Wang, Zixiao Huang, Tailai Zhang, Yuhua Tang, **Ruochun Jin***

**摘要 Abstract**: Large Language Models (LLMs) execute step-by-step reasoning to solve complex tasks, where the data generated during this stepwise problem-solving process, termed "thought", enhances reasoning performance and provides interpretability. However, fully exploiting these thoughts remains challenging due to the following limitations: (1) the lack of a data model for managing various forms of thought; (2) the current evaluation of LLM reasoning merely focuses on the output accuracy without analysis of thought; and (3) existing LLM optimization methods that utilize thought ignore its potential thinking patterns and lack interpretability. In order to overcome these challenges, we propose an efficient algorithm that models thought as graphs by capturing the dependencies between variables in the programs that interact with LLMs to ensure reliable data management and mining. Based on thought graphs, we design five evaluation metrics to quantify LLM reasoning behaviors and further propose two thought-driven reasoning optimization strategies that leverage reasoning patterns mined from thought graphs to provide better interpretability than existing methods. Extensive experiments verify the effectiveness of the thought graph construction, the reasoning evaluation framework and the optimization strategies. The evaluation metrics further validate that these optimization strategies improve not only task accuracy but also the quality of the reasoning process.
