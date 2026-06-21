# AI Systems Learning Roadmap (24 Months)

目标：面向大厂 AI 应用 / AI Systems 岗位，形成 **Search + Agent + Evaluation + Deep Research** 的可验证工程能力。

学习方法：**运行项目 -> 拆模块 -> 补原理 -> 局部重构 -> 独立实现**。Fork 是阅读入口，不是收藏终点。

## 总时间线

| 时间 | 阶段 | 核心主题 | 必须交付 |
|---|---|---|---|
| 第 0-2 月 | 工程基础 | FastAPI、Git、Linux、Docker、PostgreSQL、Redis | AI Chat 后端 |
| 第 3-5 月 | RAG | BM25、Embedding、向量检索、Hybrid Search、Rerank | 企业知识库 |
| 第 6-8 月 | Search | Elasticsearch、Query Rewrite、Cross Encoder、多来源引用 | Perplexity Mini |
| 第 9-12 月 | Agent / Deep Research | Tool Calling、Planning、Reflection、Multi-hop Search | Deep Research Mini |
| 第 13-18 月 | GraphRAG / Memory / Evaluation | GraphRAG、DSPy、Memory、RAG/Agent Evaluation | GraphRAG、Memory Agent、Evaluation Platform |
| 第 19-24 月 | Research / Reliable AI | Self-RAG、CRAG、RAPTOR、HyDE、LongRAG、Agentic Search | Reliable AI System、实习作品集 |

## 第 0-2 月：工程基础

学习仓库：[full-stack-fastapi-template](https://github.com/Cheney-600d/full-stack-fastapi-template)、[redis](https://github.com/Cheney-600d/redis)。

交付 AI Chat 后端：登录、会话、多轮对话、历史记录、流式输出；PostgreSQL 持久化，Redis 缓存与限流，Docker Compose 一键启动。验收需包含 API 文档、测试、架构图和部署步骤。

## 第 3-5 月：RAG

顺序：BM25 -> Embedding -> FAISS -> Qdrant -> Hybrid Search -> Rerank。

学习仓库：[qdrant](https://github.com/Cheney-600d/qdrant)、[FlagEmbedding](https://github.com/Cheney-600d/FlagEmbedding)、[langchain](https://github.com/Cheney-600d/langchain)。

交付 Mini 企业知识库：PDF 上传、解析、切块、Embedding、检索、重排、带页码引用的回答。至少构建 30 个问题的评测集，对比 chunk size、top-k、纯向量与混合检索。

## 第 6-8 月：Search

顺序：BM25 / Filter / Keyword Search -> Hybrid Search -> Cross Encoder -> HyDE / Multi Query。

学习仓库：[elasticsearch](https://github.com/Cheney-600d/elasticsearch)、[llama_index](https://github.com/Cheney-600d/llama_index)、[haystack](https://github.com/Cheney-600d/haystack)。

交付 Perplexity Mini：联网搜索、网页抽取、去重、多来源融合、可追溯引用。验收记录 Recall@k、MRR、nDCG、引用正确率、P95 延迟和单查询成本。

## 第 9-12 月：Agent 与 Deep Research

顺序：Tool Calling -> 状态图 -> Planning -> Reflection -> Multi-hop Search -> 报告生成。

学习仓库：[langgraph](https://github.com/Cheney-600d/langgraph)、[autogen](https://github.com/Cheney-600d/autogen)、[crewAI](https://github.com/Cheney-600d/crewAI)、[OpenHands](https://github.com/Cheney-600d/OpenHands)、[open-webui](https://github.com/Cheney-600d/open-webui)。

交付 Deep Research Mini：问题 -> 规划 -> 搜索 -> 反思 -> 补充搜索 -> 引用 -> 报告。必须支持任务恢复、超时、重试、预算上限、工具错误处理和完整 trace。

## 第 13-18 月：GraphRAG、Memory 与 Evaluation

学习仓库：[graphrag](https://github.com/Cheney-600d/graphrag)、[dspy](https://github.com/Cheney-600d/dspy)、[ragas](https://github.com/Cheney-600d/ragas)、[deepeval](https://github.com/Cheney-600d/deepeval)、[mem0](https://github.com/Cheney-600d/mem0)、[LightRAG](https://github.com/Cheney-600d/LightRAG)、[PocketFlow](https://github.com/Cheney-600d/PocketFlow)、[camel](https://github.com/Cheney-600d/camel)。

交付：GraphRAG 最小重写、具备更新/遗忘/隐私删除的 Memory Agent，以及覆盖 Faithfulness、Hallucination、Relevance、Citation、任务成功率、成本和延迟的 Agent Evaluation Platform。

## 第 19-24 月：Research 与 Reliable AI System

论文顺序：Self-RAG -> CRAG -> RAPTOR -> HyDE -> LongRAG -> GraphRAG -> Agentic Search -> Memory。资源库：[Awesome-GraphRAG](https://github.com/Cheney-600d/Awesome-GraphRAG)。

最终系统统一 Search、RAG、Agent、Memory、Evaluation，具备观测、评测门禁、缓存、降级、重试、幂等、权限隔离、成本控制和失败回放。用公开评测集和自建 hard cases 做持续回归。

## 每周节奏与求职验收

- 40%：运行、调试和阅读目标仓库，只追当前项目所需模块。
- 40%：独立实现本周功能并补测试。
- 10%：原理与论文笔记。
- 10%：复盘指标、技术债与下周计划。

每 4 周做里程碑演示，每 3 个月整理可公开的架构文档、评测报告和 Demo。GitHub 最终置顶企业知识库、Perplexity Mini、Deep Research、Reliable AI System；每个作品都要有可复现部署、测试、架构图、评测数据、失败案例及性能和成本数据。
