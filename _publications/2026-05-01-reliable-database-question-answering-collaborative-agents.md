---
title: "Reliable Database Question Answering with Collaborative Agents"
collection: publications
category: conferences
permalink: /publication/2026-reliable-database-question-answering-collaborative-agents
excerpt: 'Meng Zhang（协助指导博士生）, Xiyue Wang, Yuanxi Peng, Wenjing Yang, Silin Yang, **Ruochun Jin**. **ICASSP 2026**: 17142-17146，IEEE信号处理旗舰会议，CCF推荐人工智能B类会议。已集成至开源工具 [JiuJiuBiao 九九表](https://github.com/ruochunjin/jiujiubiao)'
date: 2026-05-01
venue: 'ICASSP 2026'
paperurl: 'https://ieeexplore.ieee.org/document/11463606'
citation: 'Meng Zhang, Xiyue Wang, Yuanxi Peng, Wenjing Yang, Silin Yang, Ruochun Jin. &quot;Reliable Database Question Answering with Collaborative Agents.&quot; <i>ICASSP 2026</i>: 17142-17146.'
---

**作者 Authors**: Meng Zhang, Xiyue Wang, Yuanxi Peng, Wenjing Yang, Silin Yang, **Ruochun Jin**

**摘要 Abstract**: Large language model (LLM) based natural language interfaces to databases promise to democratize data access, yet their reliability remains a major obstacle: generated SQL queries may fail to execute, deviate from the intent of the question, or return unverified answers. This paper presents RAISR, a collaborative-agent framework for reliable database question answering. RAISR organizes multiple specialized agents to cooperate over the full answering pipeline: grounding natural language questions in the database schema, generating candidate SQL queries, executing them against the real database, and verifying the outputs through execution feedback and consistency checks. By combining collaborative reasoning with execution grounding and output validation, RAISR improves the trustworthiness of end-to-end database question answering. The framework has been integrated into the open-source toolkit JiuJiuBiao.
