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



## 一条链路，每一段一个角色，每一段各有主要问题

**源头（文档预处理）→ 中枢（召回质量）→ 出口（生成忠实度）**

答题时就按这三段说，每段谈「它是什么角色 + 最容易出的具体问题 + 对应解法 + 一个数字或现象作为记忆锚点」。

---

## 一、文档预处理：源头，最容易被低估

**⚠️ 先记住两个固定锚点**：80% 的工期花在数据上，20% 花在模型和检索上；不做增量更新，知识库会持续积累过时内容。

表格

| 子环节 | 具体问题 | 解法 |
| --- | --- | --- |
| 解析 | 多层表格被打散成文本行、分栏内容交错、页眉页脚混入正文、扫描件无文字 | 表格专用工具（Camelot、pdfplumber）输出结构化 HTML/Markdown，不与正文混排；扫描件 OCR + 后处理纠错；多格式统一归一到 Markdown |
| 清洗 | 页码、版权声明、导航目录、多版本重复、残缺标签与乱码 | 正则规则过滤；SimHash/MinHash 去重；按长度、完整性、可读性做质量打分，低分不入库 |
| 增量更新 | 产品规则、价格、功能天天变，文档腐化 | 用更新时间 / 版本号 / 内容哈希做变更检测；只重处理变更分块、替换对应向量，不采用全量重建；按场景决定历史版本保留或覆盖 |

**记忆句**：噪声不除，后患无穷 —— 搜「退货流程」返回一段「公司内部资料 请勿外传」，真正有用的内容就被挤出了上下文。

---

## 二、召回质量：中枢，最难调

**⚠️ 核心认知**：真正的问题在于「搜不准」，具体表现并不只是「搜不到」。语义相似不等于任务相关；不相关文档混进来，会主动把生成带偏。

四个主要问题与对应解法：

1. **语义鸿沟**（用户提问方式与文档写法不一致）：用户说「怎么退款」，文档写「售后退货流程指引」；患者说「胸口闷」，病历写「胸闷待查」。
→ 解法：Query 改写扩展（“怎么退款” → [退款流程，售后退货，退款申请]）、HyDE（先让模型生成假设性回答，用它的向量去检索）、混合检索（BM25 补精确匹配，Embedding 补语义）。
2. **分块两难**：切得太碎会丢上下文（定义在第 3 段、引用在第 4 段，正好被切开就失效）；切得太大则会引入噪声（整页只两行有用，却占满窗口）。
→ 解法：语义分块（按段落 / 主题边界切）、父子文档（小块召回定位，大块喂给生成）、重叠切分（相邻块保留～10% 重叠）。
3. **Top-K 取舍**：K 小漏召回，K 大带偏生成又浪费窗口。
→ 解法：粗召回 K=20 → Cross-Encoder Rerank → 精排取 Top-5；按问题复杂度动态调 K（简单问题小 K，复杂问题大 K）。
4. **向量检索的固有上限**：知识本身是图状的（实体多跳关联、需要全局归纳），再调向量检索也有上限。
→ 解法：换知识图谱或图检索思路。

**记忆句**：混合检索 + Rerank 是工业界标配；粗召回保证不漏，精排保证精度。

---

## 三、生成忠实度：出口，最容易被忽视

**⚠️ 核心认知**：召回正确了也不代表稳，这是 RAG 最隐蔽的问题，因为幻觉和正确信息混在一起，用户分辨不出来。

三个主要问题与对应解法：

1. **召回对了但模型不忠实**（文档只说「7 天内、未拆封」，模型自己补「超 7 天可协商」）
→ 四层组合：Prompt 强约束（只基于文档，没有就答「文档中未提及」）、引用溯源（每条结论必须挂文档编号，编造内容找不到出处就无法编造）、后处理校验（轻量模型或规则把回答与原文交叉比对，发现无据声明标注为未验证并回退处理）、拒绝回答机制（置信度不够宁可不答，辅以低 temperature）。
2. **Lost in the Middle**（关键文档落在上下文中间，模型 “看到了但没注意”）
→ 解法：最相关文档放首尾，次相关的放中间；Rerank 后只留 2–3 篇，不要贪多。
3. **上下文利用不充分**（给了 5 段只用 2 段，多维对比题尤其明显）
→ 解法：Prompt 明确「必须基于所有文档回答」；复杂问题拆子问题，分别检索生成再合并；强制引用溯源，迫使逐条参考。

**记忆句**：忠实度问题处理起来最隐蔽 —— 错误和正确混在一起，最难发现。

---

## 一句话答题模板（背这一段够了）

> 
> RAG 落地难不在单点，而在三段链路各自都有问题，并且级联放大。**文档预处理**是源头，最容易被低估：表格、扫描件、分栏解析出错，再加上页眉页脚噪声不清洗、知识库不增量更新，后面的召回和生成都建立在脏数据上 —— 我做过一个项目，80% 工期花在数据上。**召回质量**是中枢，最难调：真正的难点是「搜不准」，具体包括语义鸿沟、分块两难和 Top-K 取舍，我用 Query 改写加混合检索加 Rerank（20 → 5）来解决，图状知识再叠知识图谱。**生成忠实度**是出口，最容易被忽视：召回对了模型也可能编造内容，还有 Lost in the Middle 和上下文利用不足，我用 Prompt 强约束、引用溯源、后处理校验、兜底拒答四层，再配合文档排序优化。这三件事本质都是工程问题，不是算法问题 —— 调模型参数救不回来，只能在每个环节做约束。

---

## English (spoken interview version)

Shipping RAG is hard not at one point but at three stages that cascade into each other.

**Document preprocessing is the source, and the most underestimated.** Parsing is where it breaks: multi-layer tables get flattened into scattered text, column layouts interleave, headers and footers leak into the body, and scanned images have no text at all. I fix tables with dedicated tools like Camelot or pdfplumber into structured Markdown, run OCR plus post-correction on scans, and normalize every format into one intermediate representation. Then cleaning: strip page numbers, copyright lines and navigation menus with rule-based filters, dedupe with SimHash or MinHash, and gate ingestion by a quality score. Then incremental updates — knowledge bases rot if you treat ingestion as one-time. Detect changes via timestamps, version numbers or content hashes, reprocess only changed chunks instead of a full rebuild, and decide per scenario whether to keep history. In one project, about 80% of the schedule went into data work and 20% into models and retrieval.

**Recall quality is the hub and the hardest to tune.** The real problem isn't missing results, it's retrieving the wrong ones — semantic similarity isn't task relevance, and irrelevant context actively misleads generation. Three root causes: the semantic gap between how users ask and how documents are written, handled by query rewriting and expansion, HyDE, and hybrid retrieval; the chunking dilemma, where too fine loses context and too coarse adds noise, handled by semantic chunking, parent-child retrieval and overlap; and the Top-K tradeoff, handled by retrieving 20, reranking with a cross-encoder, and keeping 5, with K tuned to question complexity. When the knowledge is genuinely graph-shaped with multi-hop relations, vector recall hits a ceiling and you need graph retrieval.

**Generation faithfulness is the exit, and the most overlooked.** Even with correct retrieval the model may add facts the documents never state — and that's dangerous precisely because hallucinations sit next to correct facts and users can't tell them apart. I use four layers: hard prompt constraints that permit "not mentioned in the documents" as an answer, mandatory citation of source documents so unsupported claims have nothing to cite, post-generation verification that cross-checks the answer against source text and tags unverified claims, and an abstain mechanism that prefers refusal over fabrication. Then there's lost-in-the-middle: put the most relevant documents at the start and end, and keep only the top 2–3 after reranking. And underuse of context, fixed by explicit "must use all provided documents" instructions, sub-question decomposition for multi-dimensional queries, and citation forcing.

The common thread: these are engineering problems, not algorithmic ones. No parameter tuning fixes them — you constrain every stage of the pipeline.




## ANN 检索

### 面试官：文档量到百万级，你们怎么做检索加速？

**答题逻辑：先讲问题 → 再讲取舍 → 再讲方案 → 最后讲参数和边界。**

" 暴力检索的复杂度是 \(O(N\cdot d)\)。一百万条 768 维向量，一次查询就是七亿多次乘加，单机根本扛不住，延迟会到秒级。所以生产上一定用 ANN，近似最近邻。

**ANN 的核心取舍只有一句话：允许不是绝对最近，只要足够近。用少量召回率换数量级的速度。**

主流三条路线，差别在 ' 用什么结构减少比较次数 '：

表格

| 算法 | 怎么省计算 | 代价 |
| --- | --- | --- |
| **HNSW** | 建多层图，上层稀疏做粗导航，下层稠密做精搜 | 查询最快，但图结构占内存大 |
| **IVF** | 先聚类，查询时只搜最近的几个簇 | 内存省、可调精度，但需要训练，边界样本容易漏 |
| **PQ** | 把向量切片量化压缩，用压缩码算距离 | 内存降一个数量级，但有量化误差 |

## 面试官：HNSW 你调过吗？关注哪些参数？

" 调过，核心就三个，各自控制一头：

- **`M`**：每个节点保留多少邻居。越大图越连通、召回越高，但内存线性上涨（每节点约 \(M\times 2\times 4\) 字节的链接开销）。常用 16–64。
- **`ef_construction`**：建图时的候选队列宽度。越大图质量越好，但建索引时间显著变长。常用 100–200。
- **`ef_search`**：查询时的候选宽度。**这是唯一能在不改索引的前提下运行时调节的旋钮**—— 调大召回高、延迟高；调小反之。

工程上的做法是：索引用较大的 `ef_construction` 一次建好，线上按 SLA 动态调 `ef_search`，在 P99 延迟的约束下把召回顶到最高。"

## 面试官：ANN 召回到了瓶颈怎么办？

" 我不指望 ANN 解决精度问题，它只负责加速。精度往下游推：

- **召回不够**：提高 `ef_search`、换 IVF 的 `nprobe`、或叠加多路召回（向量 + BM25）
- **内存不够**：上 PQ 或 IVF-PQ 量化压缩，接受小幅精度损失
- **过滤条件多**（比如只查某个租户）：一定要用**带过滤的向量检索**（pre-filter），不要让系统先检索再过滤 —— 后者在过滤条件选择性高时召回会崩掉

所以我的分层是：**ANN 保速度，混合召回保覆盖，Rerank 保精度。**"

---

## 二、向量数据库选型

### 面试官：你们用的什么向量库？为什么选它？

**答题逻辑：先分类 → 再定位 → 再讲我的判断依据 → 最后给验证方法。别只报名字。**

" 我选型时第一步不是比功能，是先分清两类东西 —— 这个区别决定了后面所有问题：

表格

|  | FAISS | Milvus | Qdrant |
| --- | --- | --- | --- |
| **本质** | 一个**库**，跑在你进程里 | 一个**数据库**，独立服务 | 一个**数据库**，独立服务 |
| 持久化 | 要自己写 | 原生 | 原生 |
| 分布式 / 多副本 | 不支持 | 支持 | 支持（集群模式） |
| 元数据过滤 | 弱，基本靠自己 | 支持 | **支持得很好，带 payload 索引** |
| 上手成本 | 最低，import 就能用 | 最高，依赖多组件 | 低，单二进制起 |
| 合适规模 | 百万级以下、离线批处理 | 亿级 | 千万级 |

**三个的定位其实很清楚：**

- **FAISS** 是算法库，不是数据库。它把索引做得极快，还支持 GPU，但持久化、扩容、过滤、并发全得你自己搭。适合做原型验证和离线批量计算，不适合直接当线上存储。
- **Milvus** 是重装方案。云原生架构、多索引类型、分布式和副本都成熟，缺点是组件多（依赖 etcd、对象存储、消息队列），运维门槛高。**亿级、多租户、要求高可用时选它。**
- **Qdrant** 是轻装方案。Rust 写的单二进制，部署简单，带过滤的检索做得最顺手，千万级以内非常合适。**中小规模生产、过滤条件复杂的场景选它。**

**我的实际选型理由是这样：** 当时业务要求多副本 + 原生持久化 + 按租户过滤，FAISS 全都不满足，Qdrant 当时生态还不够成熟，所以选了 Milvus。如果只是做个 Demo 验证效果，我会直接用 FAISS，十分钟就能跑起来。"

## 面试官：怎么验证选型是对的？

" 不靠感觉，看四个指标在**真实数据分布**上跑出来的结果：

1. **Recall@K**（对比暴力检索的 ground truth，比如 10 万条抽样）
2. **P99 延迟**（不是平均延迟，尾延迟才决定用户体验）
3. **内存占用 / 单条成本**
4. **过滤条件下的召回衰减**（这是最容易被忽略、上线后才爆的一项）

选型不是选最强，是选**在你的规模、你的过滤模式、你的运维能力下最不别扭的那个**。"

---

## 三、English summary for interview

**Q: How do you speed up retrieval at million-document scale?**

"Brute-force search is \(O(N\cdot d)\) — a million 768-dim vectors means roughly 700 million multiply-adds per query, which lands in the seconds. So we use ANN. The core tradeoff is one sentence: **allow approximate neighbors, not exact ones — trade a little recall for orders of magnitude in speed.**

Three main approaches, differing in how they avoid full comparison. **HNSW** builds a multi-layer proximity graph — sparse upper layers for coarse navigation, dense lower layers for precise search; fastest queries, but the graph is memory-hungry. **IVF** clusters vectors first and only probes the nearest few clusters; cheap on memory and tunable, but needs training and can miss boundary cases. **PQ** quantizes and compresses vectors so distance is computed on compact codes; roughly a 10x memory reduction with some quantization error.

For HNSW I tune three knobs. `M` is neighbors per node — higher means better connectivity and recall, linear memory growth, typically 16 to 64. `ef_construction` is the build-time candidate width — higher means a better graph but slower indexing, typically 100 to 200. `ef_search` is the query-time candidate width, and **it's the only knob you can turn at runtime without rebuilding** — so we build once with a generous `ef_construction` and adjust `ef_search` online to hit P99 latency while maximizing recall.

I don't expect ANN to fix precision — it only buys speed. Precision is pushed downstream: higher `ef_search` or `nprobe` or hybrid recall for coverage, and reranking for final precision. Two things bite in production: memory, solved by PQ or IVF-PQ at a small recall cost; and metadata filters, which **must** be handled as filtered vector search (pre-filter) rather than search-then-filter — post-filtering collapses recall when the filter is selective."

**Q: Which vector database did you choose, and why?**

"I start by distinguishing two categories, because that determines everything else. **FAISS is a library**, running in your process — extremely fast, GPU-capable, but persistence, replication, filtering and concurrency are all on you. It's for prototyping and offline batch work, not for serving as the system of record. **Milvus and Qdrant are databases.** Milvus is the heavyweight — cloud-native, distributed, multiple index types, mature replication, but many moving parts to operate; it's the right call at hundreds of millions of vectors with multi-tenancy and HA requirements. Qdrant is the lightweight — a single Rust binary, easy to deploy, and the best-in-class payload filtering; a great fit up to tens of millions with complex filter conditions.

My actual reason for choosing Milvus was concrete: we needed replication, native persistence and per-tenant filtering, FAISS satisfied none of those, and Qdrant's ecosystem wasn't mature enough at the time. For a quick demo I'd just use FAISS and be running in ten minutes.

To validate the choice I look at four numbers on the real data distribution: **Recall@K against brute-force ground truth on a sampled subset, P99 latency rather than average, memory per vector, and recall degradation under filter conditions** — that last one is the most commonly overlooked and the most common post-launch surprise. Selection isn't about picking the strongest engine; it's picking the one least awkward at your scale, with your filter patterns, under your ops capability."

---

**One-liner if they push for a single sentence:**

> 
> ANN 用召回率换延迟，HNSW 快但吃内存、IVF 省但要训练、PQ 压内存但有量化损失；库和数据库先分清，再按规模、过滤模式和运维能力选。





## 一条链路，五个环节，各管一件事

「检索不准」不是一个问题，它是四个环节的四种失败：

**切分（信息单元是否完整）→ 嵌入（语义坐标是否对齐）→ 召回（候选是否覆盖）→ 排序（精度是否够）→ 生成（输出是否忠实）**

上游错了下游救不回来。面试时先给出这条链，再往里面填内容，比零散报方案高一档。

---

## 一、向量检索为什么只是「大概相关」？

### 面试官：向量检索的打分为什么不够准？

" 因为编码时**问题和文档互不知道对方存在**。

Bi-Encoder 是双塔结构：query 走一个编码器，doc 走另一个，各自独立压成一个向量，最后算一次余弦相似度。好处是**文档向量可以离线预计算、建索引**，所以百万级也能毫秒响应。代价是**两侧没有交互**—— 一个 768 维向量要把整段文档的意思压进去，否定词、数字、条件限定这些细粒度信息很容易被抹平。

所以它只能判断 "大致同一个话题"，判断不了 "这段是否精确回答了这个问题"。"

### 面试官：那精度怎么补？

" 用 Cross-Encoder 做精排。它把 query 和 doc **拼成一个序列**送进模型（`[CLS] query [SEP] doc`），全交叉注意力，两侧每个 token 都能互相看见，输出一个相关性分数。

精度高很多，但**不能预计算**——N 个候选就要跑 N 次前向，延迟随候选数线性增长，没法对百万级做。

所以生产上是两段式：

表格

| 阶段 | 模型 | 候选量 | 目标 |
| --- | --- | --- | --- |
| 召回 | Bi-Encoder | 百万 → Top-100 | 快，保证**不漏** |
| 精排 | Cross-Encoder | 100 → Top-5 | 准，保证**不脏** |

**一句话：检索是粗筛快捞，Rerank 是精排提准。**

补充一个折中方案：ColBERT 这类 late interaction 模型保留 token 级向量，用 MaxSim 做细粒度匹配，可以预计算但存储开销大 —— 问到这个层面说明你读过论文，不是只调过 API。"

---

## 二、文档怎么切？

### 面试官：chunk 策略你们怎么定的？

" 三种主流策略，本质是在**「语义完整」和「成本可控」之间选位置**：

表格

| 策略 | 怎么做 | 优点 | 缺点 | 适用 |
| --- | --- | --- | --- | --- |
| **固定长度** | 每 N token 一刀切 | 简单、长度可预测 | 不管语义边界，句子会被拦腰切断 | 日志、纯文本流水 |
| **递归切分** | 按 `段落 → 句子 → 标点 → 字符` 优先级递归找切点 | 尽量落在自然边界，长度仍可控 | 不理解内容 | **生产默认选择** |
| **语义切分** | 相邻句子算 embedding 相似度，低于阈值处断开 | 理论上最贴语义 | 要先把每句都 embed 一遍，成本高、慢 | 少量高质量语料 |

但实际工程里，我还会加一种更实用的：**结构感知切分**—— 按 Markdown 标题、HTML 标签、PDF 章节切，**表格整块保留不切**。很多 "语义切分" 想解决的问题，靠尊重文档原有结构就解决了，成本还低一个量级。"

### 面试官：chunk_size 和 overlap 怎么定？

" 两个都是**权衡量，没有标准答案**，但有判断方向：

- **chunk 太小**：检索精准，但上下文被切碎，模型拿到半句话看不懂
- **chunk 太大**：上下文完整，但一个向量要表达多个主题，语义被平均掉，检索反而不准，还浪费 token

经验区间：中文 300–800 字，英文 256–512 token；**并且要按文档类型分开调**—— 产品手册可以大，FAQ 应该小（一问一答本身就是天然边界）。

**overlap** 的作用只有一个：防止关键信息正好落在切割点上被截断。常用 chunk_size 的 **10%–20%**。再大就只是重复存储、浪费检索位。"

---

## 三、Embedding 模型怎么选？

### 面试官：你们用什么 embedding 模型？为什么？和 OpenAI 的比过吗？

" 我看四个维度，按优先级排：

1. **语言与领域匹配**—— 中文场景先看 C-MTEB，别只看英文 MTEB
2. **部署方式**—— 要数据不出域就必须本地开源；能走 API 就省事
3. **维度与成本**—— 直接决定存储和检索开销
4. **最大输入长度**—— 决定 chunk 能开多大

中文场景我的默认答案是 **bge-large-zh-v1.5**：C-MTEB 中文榜靠前、开源可本地部署、1024 维、社区成熟。如果要一个模型同时覆盖中英、还想兼顾稀疏检索和多向量，会用 **bge-m3**。英文场景或不介意走 API，OpenAI 的 `text-embedding-3-small` 更省事，工程成本最低。"

### 面试官：维度是不是越高越好？

" 不是。维度是**表达能力**和**存储检索成本**的乘积权衡。

1024 维基本是当前性价比拐点：再往上到 3072 维，检索效果提升有限，但存储直接翻三倍，相似度计算和内存带宽开销同比上升，索引构建也变慢。**多花的钱买不到等比例的召回提升。**

另外两个坑必须提：

- **换模型必须重建全库索引**，不同模型的向量空间不通用，混用等于随机检索
- **榜单排名不能直接当结论**—— 一定要在自己的业务数据上跑一版 Recall@K，通用榜单和你的领域分布经常不一致 "

---

## 四、检索效果不好，从哪查？

### 面试官：检索准确率不达标，你怎么优化？

" 我不会一上来就调 Top-K，而是**沿链路逐段排除**，因为每一段的失败长得很像：

表格

| 环节 | 自检问题 |
| --- | --- |
| 解析 | PDF 表格提取准不准？扫描件有 OCR 吗？多格式适配做了吗？ |
| 切分 | chunk_size 按文档类型调过吗？overlap 够不够？表格被切断了吗？ |
| 召回 | 纯向量还是混合？术语场景加 BM25 了吗？ |
| 排序 | 有没有 Rerank？Top-K 是 5 还是 20？ |
| 生成 | Prompt 约束和幻觉兜底有没有做？ |

定位到环节之后，再上四种进阶手段：

1. **Query 改写**—— 短问、模糊问先用 LLM 改成检索友好的表述（和 HyDE 的区别：改写还是问句，HyDE 换成陈述句语体）
2. **多路召回**—— 原问、改写问、关键词、子问题各检一遍，RRF 合并去重
3. **Parent-Child**—— 小 chunk 建索引做精确定位，命中后回溯父 chunk 补完整上下文
4. **邻域扩展**—— 命中一个 chunk 就把前后邻居一起带上

**加分项是把效果说成数字**：例如 ' 加 Rerank 后 Top-5 召回从 71% 提到 89'、' 专业术语场景混合检索比纯向量高约 25%'。"

---

## 五、检索对了，模型还是编，怎么办？

### 面试官：RAG 检索到正确信息，模型还是幻觉，怎么处理？

" 先分类，因为两类幻觉根因不同。**内在幻觉**是和检索结果矛盾（文档写 91%，它说 95%）；**外在幻觉**是编了文档里没有的内容。六种手段可以组合成四层：

表格

| 层 | 手段 | 作用 |
| --- | --- | --- |
| 事前 | Prompt 强约束「只基于检索结果」+ temperature 0.1–0.3 | 从源头降编造倾向 |
| 事中 | 强制引用标注，每条结论挂对应 chunk | 让幻觉可见、可核查 |
| 事后 | 输出自校验（逐句回查证据，无据标「未验证」）+ 答案与检索结果相似度对齐 | 拦住无据内容 |
| 兜底 | Top-1 相似度低于阈值直接答「未找到相关信息」 | 宁可拒答，不给假答案 |

**关键是不止说 ' 我用了 Prompt 约束 '，而要说组合了几层、量化了多少**：例如 'Prompt 约束 + 自校验 + 低温度三层叠加，幻觉率从 30% 降到 12%'。"

---

## English summary for interview

**On why vector search is only roughly accurate**

"Because a Bi-Encoder encodes query and document independently — neither knows the other exists. Each side is compressed into a single vector, which is what makes offline precomputation and millisecond search over millions of documents possible, but it also flattens out negation, numbers and conditional qualifiers. So it can tell you two texts are broadly on the same topic, not whether this passage precisely answers this question."

**On fixing precision**

"Add a Cross-Encoder reranker. It concatenates query and document into one sequence so every token on both sides can attend to each other, producing a much sharper relevance score. The cost is that it can't be precomputed — N candidates means N forward passes. So production runs two stages: Bi-Encoder recall from millions down to the top hundred for coverage, then Cross-Encoder reranking down to the top five for precision. Coarse and fast, then slow and exact. If they want depth, mention ColBERT-style late interaction as the middle ground — token-level vectors with MaxSim, precomputable but storage-heavy."

**On chunking**

"Three mainstream strategies trade semantic integrity against cost. Fixed-length is simple and predictable but cuts sentences in half. Recursive splitting walks paragraph, then sentence, then punctuation, and is the production default. Semantic splitting embeds each sentence and breaks at similarity valleys — theoretically best, but you pay to embed everything first. In practice I also use structure-aware splitting by Markdown headings or HTML tags, keeping tables intact; much of what semantic splitting buys, respecting the document's own structure gets cheaper. Chunk size is a pure tradeoff — too small and the model sees half a sentence, too large and one vector has to average over several topics, which hurts retrieval. Chinese 300 to 800 characters, English 256 to 512 tokens, tuned per document type. Overlap at 10 to 20 percent exists only to avoid severing information at the cut point."

**On embedding model selection**

"Four criteria in priority order: language and domain match, deployment mode, dimensionality and cost, and max input length. For Chinese my default is bge-large-zh-v1.5 — strong on C-MTEB, open source, 1024 dimensions. For bilingual with sparse and multi-vector support, bge-m3. For English or when an API is acceptable, OpenAI's text-embedding-3-small is the lowest engineering cost. Higher dimensionality is not better: 1024 is the value inflection point, and going to 3072 gives limited recall gains at three times the storage. Two traps worth flagging: swapping embedding models requires rebuilding the entire index because vector spaces aren't compatible, and leaderboard rank doesn't transfer — always run Recall@K on your own data."

**On retrieval underperforming**

"I don't start by tuning Top-K; I isolate the stage, because failures at different stages look alike. Parsing: are PDF tables and scans handled? Chunking: tuned per document type, tables kept whole? Recall: hybrid with BM25 for terminology? Ranking: is there a reranker? Generation: is the prompt constrained? Then four advanced moves: query rewriting, multi-route recall with RRF fusion, parent-child retrieval where small chunks index and parents are returned for context, and neighbor expansion. And I quantify — after reranking, top-5 recall went from 71 to 89 percent; hybrid beat pure vector by about 25 percent on domain terminology."

**On hallucination**

"Split by type first. Intrinsic means the answer contradicts the retrieved evidence — the document says 91 percent and the model says 95. Extrinsic means it invents content that was never retrieved. Then four layers: prompt constraints with low temperature up front; mandatory citation per claim so fabrication has nothing to cite; a self-check pass that verifies each sentence against the evidence and tags unsupported claims as unverified, plus similarity alignment between answer and chunks; and a fallback that returns 'not found in the materials' when the top score falls below threshold. Don't just say you used prompt constraints — say how many layers and what it moved, for example three layers taking hallucination from 30 down to 12 percent."

---

**一条收束句（中英都可直接说）**

> 
> 检索这套工程的本质是：每一环只解决自己那一环的问题，然后用下一环兜住上一环的误差 ——**切分保完整、嵌入保对齐、召回保覆盖、Rerank 保精度、约束保忠实**。指望任何单点解决全部，都会在另一个环节翻车。






## 这些追问其实只在问 6 个取舍

RAG 的面试题看着零散，但每道题背后都对应一条**权衡轴**。记住轴，答案可以现场推导，不用背：

表格

| 轴 | 矛盾双方 | 相关追问 |
| --- | --- | --- |
| **① 召回 vs 精度** | 找得到 / 找得准 | 混合检索权重、Top-K、Rerank |
| **② 覆盖 vs 噪声** | 宁可多捞 / 宁可少给 | 模糊 query、多路召回、Parent-Child |
| **③ 延迟** | 快 / 全 | 端到端优化、流式、索引参数 |
| **④ 新鲜度 vs 稳定** | 更新快 / 一致性 | 索引更新三策略 |
| **⑤ 成本** | 省 token / 保质量 | 成本控制、模型路由、缓存 |
| **⑥ 安全与忠实** | 有用 / 不出事 | 幻觉、权限、注入 |
| **架构决策** | 知识 / 行为 | RAG vs 微调 |

下面每题都按「判断依据 → 答案 → 边界」三段说，方便口述。

---

## 轴①：召回 vs 精度

### Q：混合检索权重怎么调？向量和 BM25 各占多少？

**判断依据**：这不是调参问题，是**分数可比性**问题。

" 两种做法。一是固定权重（向量 0.7 / BM25 0.3），在验证集上试最优点；二是用 **RRF** 只融合排名、不设权重。

我生产上默认用 RRF，理由很具体：**向量分数是余弦相似度（0~1），BM25 是无上界的关键词打分，两者尺度完全不同，直接加权必须先归一化，而归一化方式本身又是一个超参。** RRF 只吃排名，天然规避了这个问题：

\(\text{score}(d)=\sum_{i}\frac{1}{k+\text{rank}_i(d)},\quad k\approx 60\)

另一个原因是：不同 query 的最优权重差异极大 —— 术语型 query 该偏 BM25，口语型该偏向量，固定权重必然有一半场景不最优。"

### Q：Top-K 设多少？大了小了各有什么问题？

**判断依据**：K 是**双向代价**，不是越大越好。

"K 小（比如 3）漏召回，答案不完整；K 大（比如 20）噪声混进来，反而把生成带偏，token 和幻觉率一起涨。

所以我不设单一 K，而是**分两段**：召回段放大到 K=20~50 保覆盖，精排段用 Rerank 压到 5 保精度。如果没上 Rerank，那 K=5~10 是比较稳的平衡点。"

### Q：Rerank 到底解决了什么？

**判断依据**：Bi-Encoder 和 Cross-Encoder 的能力差。

"Bi-Encoder 两侧独立编码，只能判断 ' 同一个话题 '；Cross-Encoder 把 query 和 doc 拼在一起过一遍，能判断 ' 是否精确回答了这个问题 '。代价是不能预计算，只能对少量候选做。所以标准流水线是 **Top-20 召回 → Rerank → Top-5 进生成**。"

---

## 轴②：覆盖 vs 噪声

### Q：用户问题很模糊，检索不到东西怎么办？

**判断依据**：先分清楚是 "信息不够" 还是 "表达不好"。

" 三层递进，成本从低到高：

1. **改写**—— 表达不好，就用 LLM 改写成更具体的检索语句
2. **多路召回**—— 不确定哪种表述更好，就同时用原问、改写问、关键词、子问题各检一遍，RRF 合并
3. **反问澄清**—— 如果是信息本身不足（' 我这个能退吗 '，没说是什么），那就该让 Agent 先追问，而不是硬检索

**第三层很重要**：能问的时候问，比猜对更可靠。这就是 "正确失败"。"

### Q：为什么要 Parent-Child？

" 因为 ' 检索精度 ' 和' 上下文完整性 ' 要的东西不一样。检索希望 chunk 小（向量聚焦、匹配准），生成希望 chunk 大（上下文完整）。Parent-Child 就是拆开满足：**小 chunk 建索引负责命中，命中后回溯父 chunk 负责喂给模型。** 邻域扩展是同一思路的简化版。"

---

## 轴③：延迟

### Q：端到端延迟怎么优化？

**判断依据**：先把延迟拆开，否则优化不到点上。

" 总延迟 = 检索 + Rerank + **首 token 时间** + 生成时间，四段各自优化手段不同：

表格

| 段 | 手段 |
| --- | --- |
| 检索 | HNSW 参数调优（把检索压到 50ms 内）、索引常驻内存、减少候选 |
| Rerank | 只对 Top-20 做、小模型、能并行就并行 |
| 首 token | vLLM/PagedAttention 部署、KV Cache 复用、Prompt 压缩 |
| 生成 | 流式输出、控制输出长度、按复杂度路由到小模型 |

**一个容易说错的点**：流式输出并不减少总时长，它改善的是**感知延迟**—— 用户先看到字就不觉得卡。这个区分说出来，面试官会知道你分得清。"

---

## 轴④：新鲜度 vs 稳定

### Q：文档更新了，索引怎么更新？

**判断依据**：更新频率决定策略，不是越实时越好。

" 三种，按更新频率选：

表格

| 策略 | 做法 | 适合 |
| --- | --- | --- |
| **全量重建** | 重跑整条管道 | 日级 / 周级更新，简单可靠 |
| **增量更新** | 只重 embed 变更文档，替换对应向量 | 实时性要求高 |
| **双写切换** | 新旧索引并行写，切换时零停机 | 不能停服、要能回滚 |

**必须补的坑**：增量更新最难的不是 ' 加新的 '，是**删除和修改**—— 旧向量不清理就会一直污染召回；另外 embedding 模型一旦升级，增量方案直接失效，必须全量重建，因为向量空间不兼容。"

---

## 轴⑤：成本

### Q：Token 成本怎么控制？

" 四个方向，按收益排序：

1. **压缩进上下文的量**——Rerank 把 20 压到 5，比任何 prompt 技巧都省
2. **模型路由**—— 简单问答走小模型，复杂推理才上大模型
3. **缓存**—— 相同 / 相似 query 的检索结果和答案都缓存，FAQ 类场景命中率很高
4. **上下文窗口管理**—— 多轮对话只保留与当前问题相关的历史，不要整段带上 "

---

## 轴⑥：安全与忠实

### Q：幻觉怎么处理？

" 先分类：**内在幻觉**（与证据矛盾）和**外在幻觉**（编造证据里没有的内容）。四层组合：**Prompt 强约束 + 强制引用 + 输出自校验 + 低分兜底拒答**，再配低温。

核心表述是：' 我说了组合了几层、量化了多少 '，而不是 ' 我用了 Prompt 约束 '。"

### Q：10 万用户的系统，安全上要注意什么？

" 三件事：**文档权限隔离**（检索阶段就按用户身份过滤，不是检索完再筛 —— 后者会泄露也能被推断出来）、**Prompt Injection 防御**（检索到的文档内容一律当不可信数据，不能当指令）、**敏感信息过滤**（输出侧再过一遍脱敏）。"

---

## 架构决策：RAG vs 微调

" 一句话：**知识用 RAG，行为用 SFT。**

知识频繁更新、需要溯源 → RAG，改库即生效。输出格式、话术风格、工具调用范式要稳定 → 微调。多数场景先 RAG，确有行为稳定性问题再叠微调，两者不冲突。"

---

## 综合题：设计一个 10 万用户的 RAG 知识库

**按五层讲，每层加一句 "为什么这样"：**

表格

| 层 | 内容 | 关键判断 |
| --- | --- | --- |
| **数据层** | 解析 → 清洗 → chunk → embed → 向量库 + ES 双写 | 双写是为了**既能语义检索又能关键词检索** |
| **检索层** | 混合检索 + RRF + Rerank，20 → 5 | 覆盖靠混合，精度靠 Rerank |
| **生成层** | 推理服务 + Prompt 模板 + 幻觉约束 + 引用 | 忠实度在这里兜 |
| **工程层** | Redis 缓存热点、文档更新异步化、指标监控 | 缓存吃的是**长尾 query 的重复率** |
| **安全层** | 权限过滤、注入防御、脱敏 | 权限要在**检索前**生效 |

**再加一句别人容易漏的**：10 万用户真正的难点不是单次检索，是**峰值 QPS 和成本曲线**。所以我会先做容量估算（日均 query 数 × 峰值系数 × 单次 token 成本），再决定缓存策略和是否要分层模型路由 ——**架构是为成本曲线服务的，不是为功能列表服务的。**

---

## 一套万能答题模板

> 
> 这道题本质上是在权衡 X 和 Y。我的判断依据是 Z（数据规模 / 延迟要求 / 更新频率 / 安全等级）。具体做法是 A，因为……。代价是 B，所以我会用 C 兜住。

**六条轴的记忆口诀**：**准（精度）、全（覆盖）、快（延迟）、新（新鲜）、省（成本）、稳（安全）。**

---

## English summary for interview

**One framing sentence first:**

"These follow-up questions look scattered, but each one is really asking you to trade off one of six axes: **recall versus precision, coverage versus noise, latency, freshness versus consistency, cost, and safety.** Once you name the axis, the answer follows."

**Hybrid weights.** "Fixed weights like 0.7 vector and 0.3 BM25 require tuning a validation set, but the deeper problem is scale mismatch — cosine similarity is bounded at 0 to 1 while BM25 is unbounded, so you'd have to normalize first, and the normalization is another hyperparameter. RRF sidesteps it by fusing ranks instead of scores: sum of 1 over (k plus rank), with k around 60. It's also more robust because the optimal weight varies wildly by query type — terminology-heavy queries want BM25, conversational ones want vectors."

**Top-K.** "K has two-sided cost. Too small misses documents, too large injects noise that derails generation and inflates tokens and hallucination. So I split it: recall wide at 20 to 50 for coverage, then rerank down to 5 for precision. Without a reranker, 5 to 10 is the safe balance."

**Rerank.** "Bi-Encoder judges whether two texts are on the same topic; Cross-Encoder judges whether the passage actually answers the question, because it sees both sides jointly. It can't be precomputed, so it only runs on a small candidate set — twenty in, five out."

**Vague queries.** "Three layers by cost. Rewrite when the phrasing is poor; multi-route recall when you're unsure which phrasing works, fused with RRF; and ask the user to clarify when the information itself is missing. That third layer matters — asking beats guessing, and refusing correctly is a feature."

**Parent-child.** "Retrieval wants small chunks for focused vectors; generation wants large chunks for context. Parent-child splits the difference: small chunks index and match, the parent chunk gets returned for the model."

**Latency.** "Decompose before optimizing: retrieval, rerank, time-to-first-token, and generation, each with different levers. HNSW tuning and in-memory indexes for retrieval; capping rerank candidates; vLLM with KV cache reuse and prompt compression for TTFT; streaming and model routing for generation. One distinction worth making — streaming doesn't reduce total time, it reduces *perceived* latency."

**Index updates.** "Three strategies by update frequency: full rebuild for daily or weekly, incremental for real-time, dual-write for zero-downtime cutover. The hard part of incremental isn't adding documents, it's deletes and edits — stale vectors keep polluting recall — and any embedding model upgrade forces a full rebuild because vector spaces aren't compatible."

**Cost.** "In order of payoff: shrink what enters the context by reranking aggressively, route easy queries to smaller models, cache both retrieval and answers since FAQ traffic repeats heavily, and manage the conversation window rather than replaying full history."

**Hallucination.** "Classify first — intrinsic, contradicting the evidence, versus extrinsic, inventing content. Then four layers: hard prompt constraints, mandatory citations, a self-check pass that verifies each claim against retrieved text, and a low-score fallback that returns 'not found'. Say how many layers and what it moved."

**Security.** "Permission filtering must happen during retrieval, not after — post-filtering leaks information through result counts. Retrieved documents are untrusted data and must never be treated as instructions. And output gets a redaction pass."

**RAG versus fine-tuning.** "Knowledge goes to RAG, behavior goes to SFT. Changing knowledge means changing the index; fixing format, tone or tool-calling patterns means training. Most products start with RAG and add fine-tuning only when behavior stability remains a problem."

**System design in one breath.** "Five layers — data with dual-write to vector store and Elasticsearch so you get both semantic and keyword retrieval; retrieval with hybrid recall, RRF and reranking; generation with constrained prompting and citations; engineering with hotspot caching, async ingestion and metrics; security with pre-retrieval permission filtering, injection defense and redaction. And the thing people forget: at a hundred thousand users the real constraint isn't a single query, it's the peak QPS and the cost curve, so I'd do capacity estimation first and let that decide caching and model routing."

**Memory hook:** 准、全、快、新、省、稳 — precision, coverage, latency, freshness, cost, safety.







## 一个决策阶梯（面试答题主线）

**按问题类型依次选择处理手段，不要按技术难度排序：**

表格

| 面临的问题 | 对应手段 | 判断依据 |
| --- | --- | --- |
| 知识缺失、更新快、需要溯源 | **RAG / 工具查询** | 这是知识问题 |
| 单条 Prompt 能稳定做到 | **Prompt** | 先 Prompt，后训练 |
| 输出格式、流程、话术、工具调用范式要稳定 | **SFT** | 这是行为问题，且场景高频固定 |
| 多个答案都可用，但业务更偏好某一种 | **DPO / RLHF** | 这是偏好问题 |
| 有可验证的客观 reward，且属于多步决策 | **RL** | 这属于任务成功率问题 |

**一句话记忆锚**：知识交给 RAG，行为交给 SFT，偏好交给 DPO/RLHF，可验证 reward 交给 RL。先 Prompt，后 SFT。

---

## 八个追问：一句话速答

表格

| 追问 | 核心答法 | 易错点 |
| --- | --- | --- |
| SFT vs RAG | 知识用 RAG，行为用 SFT。外部知识、动态知识、需要引用来源 → RAG；输出格式、任务流程、话术风格、工具调用范式 → SFT | 不要把动态知识硬塞进模型 |
| SFT vs Prompt | 先 Prompt，后 SFT。Prompt 能稳定解决就不训练；Prompt 很长、很脆、不稳定，且场景高频固定，才考虑 SFT | 别一上来就训练 |
| SFT vs RLHF | SFT 学示范（老师给标准答案），RLHF 学偏好（人类告诉模型哪个答案更好） | 两者是不同阶段的训练目标，并非同类方法二选一 |
| DPO vs RLHF | RLHF 通常要先训 Reward Model，再用 PPO 优化；DPO 直接用偏好对优化，流程更简单更稳。但 DPO 依赖高质量偏好数据，不适合多步环境反馈任务 | DPO 不是万能替代 |
| PPO 是什么 | 强化学习优化算法，**不是标注方法**。RLHF 里用来按 reward 优化模型，同时约束模型不要偏离原模型太远，避免训崩 | 最常见错误：把 PPO 当标注方式 |
| 垂类微调为什么容易失败 | 数据质量差、任务边界不清、硬塞动态知识、没有评测集、只看主观体验、基模升级后收益被抹平 | 六条按 “数据→边界→知识→评测→观察→基模” 的顺序记 |
| Agent 场景 RL 的价值 | Agent 是多步决策而非纯文本生成，RL 可优化工具选择、参数填写、检索策略、任务完成率 | 前提是 reward 清晰 + 安全边界 |
| 微调后怎么上线 | 不直接全量替换：灰度发布、A/B 测试、监控指标、保留回滚。监控幻觉率、格式错误率、人工接管率、投诉率、成本与延迟 | 上线是工程问题，不是模型问题 |

---

## 主答题（中文口述精简版，可直接背）

我不会把 SFT、RLHF、RL 理解成单纯的 “给模型补知识”。基模越来越强，那些只靠少量 QA 补通用知识、又没有评测闭环的低质量垂类微调，价值确实会被抹平。

但这不代表微调没用了 ——**它的价值正从 “补能力” 转向 “控行为、控偏好、控成本、控风险”。**

SFT 更适合让模型在固定业务场景里稳定按指定格式、指定流程、指定话术输出，而不是把动态业务知识硬塞进模型；知识更新频繁的场景我优先用 RAG 或工具查询。RLHF/DPO 更适合解决偏好问题，例如客服先安抚还是先解释规则，或者安全场景里应当拒答到什么程度，这些都不是单纯的知识问题。更广义的 RL 适合有明确 reward 的任务，例如代码单测、数学答案、Agent 工具调用、多步任务完成率；它的价值点在于优化多步决策和任务成功率，并不在于让模型更会聊天。

因此我的判断顺序是：能靠 Prompt、RAG、规则或工具解决的就先解决；知识问题优先 RAG；行为稳定性问题再考虑 SFT；偏好对齐考虑 DPO/RLHF；只有存在可验证 reward 时，才使用更重的 RL。

最后，**微调值不值得做不能靠感觉，而要看评测集、线上指标、成本收益和风险控制。**如果没有高质量数据、没有 eval、没有上线监控，我不会贸然做微调。

---

## English (spoken interview version)

I don't treat SFT, RLHF or RL as a way of injecting knowledge into a model. As foundation models get stronger, low-quality vertical fine-tuning — the kind that bolts on a small QA set for general knowledge with no evaluation loop — will be washed out.

That doesn't make fine-tuning unnecessary. Its value shifts from adding capability to controlling behavior, preferences, cost and risk.

SFT is best for making a model reliably follow a specified format, workflow and tone in a fixed business scenario, not for stuffing dynamic business knowledge into weights. When knowledge changes frequently, I prefer RAG or tool calls. RLHF or DPO is better suited to preference problems — multiple answers are acceptable but the business prefers one, like whether a support reply should reassure first or explain policy first, or how far a safety-sensitive scenario should refuse. Broader RL fits tasks with a verifiable reward — unit tests, math answers, agent tool calls, multi-step task completion. Its value is optimizing multi-step decisions and task success rates, not making the model chattier.

So my decision order is: exhaust prompts, RAG, rules and tools first. Knowledge problems go to RAG. Behavior stability goes to SFT. Preference alignment goes to DPO or RLHF. Only when a verifiable reward exists do I consider heavier RL.

And whether fine-tuning is worth doing shouldn't be decided by intuition — it needs an evaluation set, online metrics, cost-benefit analysis and risk control. Without high-quality data, eval and production monitoring, I wouldn't fine-tune at all.

**English one-liners for follow-ups**
Knowledge → RAG; behavior → SFT. Prompt first, train later. SFT learns demonstrations, RLHF learns preferences. DPO skips the reward model and optimizes directly on preference pairs, but needs high-quality preference data. PPO is an RL optimization algorithm, not an annotation method. Vertical fine-tuning fails from bad data, unclear task boundaries, stuffing in dynamic knowledge, no eval set, subjective-only assessment, and base-model upgrades erasing the gain. RL in agents optimizes tool selection, arguments, retrieval strategy and task success, given clear rewards and safety bounds. Never ship a fine-tune by full replacement — canary, A/B, monitor, roll back, and track hallucination rate, format error rate, human takeover rate, complaints, cost and latency.


