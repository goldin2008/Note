RAG 出问题，先问一句：**是检索没搜到，还是搜到了但没用对？**

- 没搜到 → 召回、排序问题（解析、chunk、混合检索、Rerank）
- 搜到了没用对 → 忠实度问题（幻觉）

这两类问题的优化手段完全不重叠；方向答错，就白花钱。

---

## 1. 幻觉：四层防线（按执行顺序记）

两种类型：**内在幻觉** = 和证据矛盾（证据写 91%，答成 95%）；**外在幻觉** = 证据里没有的内容，模型自己补充。

表格

| 层 | 手段 | 作用 |
| --- | --- | --- |
| 事前 | Prompt 约束「只基于检索结果回答」+ temperature 0.1–0.3 | 从源头降低编造倾向 |
| 事中 | 强制引用标注，每条结论挂对应 chunk | 让幻觉可见、可核查 |
| 事后 | 输出自校验：逐句回查证据，无据标「未验证」；生成与检索结果做相似度对齐 | 拦住无据内容 |
| 兜底 | Top-1 相似度低于阈值，直接答「未找到相关信息」 | 宁可拒答，不给假答案 |

面试要点：别说 "我用了 Prompt 约束"，要说**组合了几层、量化效果多少**。例如："Prompt 约束 + 自校验 + 低温度三层叠加，幻觉率从 30% 降到 12%。"

**English（spoken）**
Hallucination in RAG comes in two types: intrinsic — the answer contradicts the retrieved evidence; extrinsic — the model adds facts that were never in the evidence.
I handle it in four layers, in execution order. Before generation: constrain the prompt to answer only from retrieved context and lower the temperature to 0.1–0.3. During generation: force citation of the source chunk for every claim. After generation: run a self-check pass that verifies each sentence against the evidence and tags unsupported claims as "unverified", plus an alignment score between answer and retrieved chunks. As a fallback: if the top-1 similarity is below threshold, return "no relevant information found" instead of letting the model improvise.
In interviews, don't just say "I used prompt constraints" — say how many layers you combined and the measured effect, e.g. three layers took the hallucination rate from 30% down to 12%.

---

## 2. 检索效果不好：先定位链路，再上手段

链路自检，五段各一句话：

- **解析**：PDF 表格、扫描件 OCR、多格式适配做到位了吗？
- **Chunk**：chunk_size 是否按文档类型调过？overlap 有没有保住跨段语义？
- **检索**：纯向量还是混合（BM25 + 向量 + RRF）？
- **排序**：Top-20 粗排 → Cross-Encoder Rerank → Top-5 精排
- **生成**：Prompt 约束与幻觉兜底

四个进阶手段：

1. **Query 改写**：模糊短问 → 改写成检索友好的具体 query
2. **多路召回**：原问、改写问、关键词、子问题各检一遍，合并去重
3. **Parent-Child**：小 chunk 建索引做精确定位，命中后回溯父 chunk 补完整上下文
4. **邻域扩展**：命中 chunk 后带上前后邻居

量化锚点：加 Rerank 后 Top-5 召回 71% → 89%；专业术语场景混合检索比纯向量高约 25%。

**English（spoken）**
When retrieval quality is poor, I debug the pipeline segment by segment rather than guessing. Parse: are PDF tables and scanned images handled properly? Chunking: is chunk size tuned per document type, and does overlap preserve cross-section meaning? Retrieval: pure vector or hybrid with BM25 plus RRF? Ranking: top-20 coarse retrieval into a cross-encoder rerank, then top-5? Generation: constrained prompt with a hallucination fallback.
Four advanced moves: query rewriting for vague questions; multi-route retrieval merging original, rewritten, keyword and sub-question results; parent-child retrieval where small chunks index for precision but return the parent chunk for context; and neighbor expansion to pull in adjacent chunks.
Anchor your answer with numbers: reranking took top-5 recall from 71% to 89%; hybrid retrieval beat pure vector by about 25% on domain terminology.

---

## 3. Agentic RAG：把检索从 "固定流程" 变成 "决策循环"

普通 RAG：问 → 检一次 → 答，检错了也照答。Agentic RAG：由 LLM 自己决定查哪个源、判断结果够不够、不够就换角度重检、复杂问题拆子问题分步查。

代价是**用 token 换质量**，所以必须配预算和停止条件（和 loop 四要素一致：目标、工具、反馈、停止条件）。

表格

|  | 普通 RAG | Agentic RAG |
| --- | --- | --- |
| 检索次数 | 固定 1 次 | 动态，LLM 决定 |
| 检索策略 | 固定 pipeline | LLM 自主选择 |
| 结果不满意 | 直接生成 | 换策略重检 |
| 复杂问题 | 容易答偏 | 拆子问题分步查 |
| Token 消耗 | 低 | 高（多次推理） |

**English（spoken）**
Standard RAG runs a fixed pipeline: retrieve once, then generate — even if the retrieval was bad. Agentic RAG turns retrieval into a decision loop: the model decides which sources to query, judges whether the evidence is sufficient, re-retrieves from another angle if it isn't, and decomposes complex questions into sub-queries.
The tradeoff is that it buys quality with tokens and latency, so it needs explicit budgets and stopping conditions — the same four loop ingredients: goal, tools, feedback, termination.

---

## 4. 大厂追问：一句话速答表

表格

| 追问 | 答法 |
| --- | --- |
| 混合检索权重怎么调 | 固定权重（向量 0.7 / BM25 0.3）靠验证集试；RRF 只融合排名不设权重，不同 query 的最优权重差异大，生产优先 RRF |
| Top-K 设多少 | 小则漏召回，大则噪音、幻觉、token 齐涨；5–10 平衡，或 Top-20 粗排 + Rerank 取 5 |
| query 太模糊 | 三层递进：Query 改写 → 多路召回合并 → 反问澄清 |
| 端到端延迟 | vLLM 部署、KV Cache 复用、流式输出、Prompt 压缩、HNSW（检索压到 50ms 内） |
| 索引怎么更新 | 全量重建（日级）、增量更新（实时）、双写切换（零停机） |
| Token 成本 | 检索结果裁剪、上下文窗口管理、大小模型路由、查询结果缓存 |
| 10 万用户知识库 | 数据层（解析→chunk→embed→向量库 + ES 双写）、检索层（混合 + Rerank）、生成层（vLLM + 模板 + 幻觉约束）、工程层（缓存 + 异步 + 监控）、安全层（权限隔离 + 注入防御 + 敏感过滤） |
| RAG vs 微调 | 知识常更新、要可溯源 → RAG；固化领域能力或改风格 → 微调；多数先 RAG，可叠加 |

**English（one-liners）**
Hybrid weights: fixed ratio tuned on a validation set, or RRF which fuses ranks without weights — RRF is safer in production. Top-K: too small loses recall, too large adds noise, cost and hallucination — 5 to 10, or retrieve 20 and rerank to 5. Vague queries: rewrite, multi-route recall, then clarify with the user. Latency: vLLM, KV cache reuse, streaming, prompt compression, optimized HNSW. Index updates: full rebuild, incremental, or dual-write with zero-downtime cutover. Cost: trim retrieved context, manage the window, route to smaller models, cache results. Ten-thousand-user design: data, retrieval, generation, engineering and security layers. RAG vs fine-tuning: RAG for frequently changing knowledge and traceability, fine-tuning for locked-in domain skills or style — usually RAG first, then combine.

---

## 5. 记忆框架：共性 + 差异

**共性（任何 RAG 题的开场）**

1. RAG 是检索 - 生成级联，先定位坏在哪一段
2. 答题结构永远是：环节 → 手段 → 量化指标
3. 幻觉看忠实度（证据是否被遵守），检索看召回与排序
4. 指标先行：召回率、Rerank 增益、幻觉率、延迟、token 成本

**差异（用来精准对应题目）**

- 幻觉题 → 证据链与忠实度
- 检索差 → 召回与排序链路
- Agentic RAG → 控制流：固定 pipeline 变决策循环
- 追问 → 具体参数与工程权衡

**万能模板（串起来讲）**

> 
> RAG 的问题我一般先分层定位：是解析和 chunk 丢了信息、检索召回不足，还是生成没忠实于证据。幻觉属于第三段，我用事前约束、引用标注、事后自校验、兜底拒答四层组合，并量化前后幻觉率。检索差就按链路逐段排查，优先上混合检索 + Rerank，再考虑 Query 改写和多路召回。复杂问题才上 Agentic RAG，因为它用 token 换质量，必须有预算和停止条件。

**收尾金句**
RAG 做得好不好，不看模型多聪明，而看**每一条结论都能追回到证据**。



## 一条级联链，串起三个难点

**文档预处理 → 召回质量 → 生成忠实度**

这三个难点并非彼此独立，它们会从上游向下级联放大：
**文档没清干净 → 召回检索出低质量内容 → 低质量文档混入上下文 → 模型被噪声带偏 → 输出幻觉。**

所以，调整 RAG 不能只盯单个环节，必须从源头开始逐层保障。这句话就是整道题的骨架。

表格

| 环节 | 定位 | 最常见的误区 | 解法 |
| --- | --- | --- | --- |
| 文档预处理 | 源头，垃圾进垃圾出 | 一上来就调 Embedding 和检索 | 解析、清洗、去重、更新机制先做扎实 |
| 召回质量 | 中枢，召回错则后段全废 | 只追求 "搜到"，不管 "搜准" | 混合检索 + Rerank：粗召回保不漏，精排保精度 |
| 生成忠实度 | 出口，召回对也可能编 | 默认 "给对了模型就会用对" | 文档排序优化、引用溯源、自校验 |

**关键提醒**："搜不准" 比 "搜不到" 更可怕，因为不相关的文档混进来，会主动把生成带偏。

---

## 参考回答（中文口述版，可直接背）

RAG 落地最难的地方不是某一个环节，而是三段链路都有问题，并且会级联放大。

**最容易被低估的是文档预处理。** 很多团队上来就调 Embedding 和检索，但文档没清干净、表格解析乱了、知识库长期没更新，后面的召回和生成都建立在脏数据上。我做过一个项目，大约 80% 的工期花在数据上，20% 花在模型和检索上。

**最难调整的是召回质量。** 核心难点有两个：一是用户提问方式和文档写法之间存在语义鸿沟；二是分块策略面临两难：切得太碎会丢失上下文，切得太大又会引入噪声。我的解法是混合检索加 Rerank：粗召回保证不漏，二次排序保证精度。

**最容易被忽视的是生成忠实度。** 召回对了，模型仍可能不忠实于检索到的内容，幻觉和正确信息混在一起，用户很难分辨。还有一个 Lost in the Middle 问题：关键文档正好落在上下文中间，模型的注意力反而不够。解法是优化文档排序和引用溯源。

这三个问题的共同点是：它们都是工程问题，并非算法问题。只调模型参数解决不了，必须在链路的每个环节做约束和保障。

---

## English (spoken interview version)

The hardest part of shipping RAG isn't any single stage — it's that all three stages have failure modes, and they cascade.

The most underestimated one is document preprocessing. Many teams jump straight into tuning embeddings and retrieval, but if parsing is broken, tables come out garbled, or the knowledge base goes stale, then both retrieval and generation are operating on dirty data. In one project I worked on, roughly 80% of the schedule went into data work and only 20% into models and retrieval.

The hardest one to tune is recall quality. Two core difficulties: there's a semantic gap between how users ask and how documents are written, and chunking is a genuine trade-off — too fine loses context, too coarse injects noise. My approach is hybrid retrieval plus reranking: coarse recall so nothing is missed, then a second-stage ranking for precision.

The most overlooked one is generation faithfulness. Even with correct retrieval, the model may not stay faithful to the retrieved documents — hallucinations and correct facts get mixed together and users can't tell them apart. There's also the "lost in the middle" problem, where the critical passage lands mid-context and gets less attention. The fix is document ordering optimization and citation-based grounding.

What these three have in common: they're engineering problems, not algorithmic ones. Tweaking model parameters won't fix them — you need guardrails and constraints at every stage of the pipeline.


