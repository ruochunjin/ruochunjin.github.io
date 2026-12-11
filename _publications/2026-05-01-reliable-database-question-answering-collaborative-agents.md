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

**摘要 Abstract**: Large language models excel at database question answering via text-to-SQL technology but often generate unreliable queries that misrepresent user intent. We propose RAISR, a master–auxiliary multi-agent framework for robust SQL parsing. Its central Refinement Agent iteratively refines SQL using ReAct-style reasoning, tool usage, and memory management, where a two-stage retrieval mechanism recalls past successful trajectories to stabilize reasoning. Three lightweight auxiliary agents, including Critic, Execution Guider, and Output Checker, provide logical verification, execution feedback, and final validation. Experiments show RAISR improves execution accuracy by 9.06% over prior agent frameworks on BIRD, with consistent gains on generalization across various benchmarks.
